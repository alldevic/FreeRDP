# syntax=docker/dockerfile:1.7
#
# Cross-build of the Windows x64 SDL3 client (sdl-freerdp.exe)
# with mingw-w64 on Ubuntu 24.04. Static linking, Release, stripped.
#
# Release build, artifacts land in ./out:
#   docker build -f ci/docker/windows/Dockerfile --output out .
#
# Development (incremental rebuilds from the working tree):
#   docker build -f ci/docker/windows/Dockerfile --target deps -t freerdp-win-deps .
#   docker run --rm -u "$(id -u):$(id -g)" \
#     -v "$PWD":/src:ro -v "$PWD/build-win":/build -v "$PWD/out":/out \
#     freerdp-win-deps build-freerdp
#
# Dependency versions follow scripts/mingw.sh of the same FreeRDP release.
# wfreerdp is not built: upstream marks it unmaintained.

ARG UBUNTU_VERSION=24.04

FROM ubuntu:${UBUNTU_VERSION} AS toolchain

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update -q -y \
 && apt-get install -q -y --no-install-recommends \
      binutils-mingw-w64 \
      ca-certificates \
      cmake \
      curl \
      g++-mingw-w64-x86-64-posix \
      gcc-mingw-w64-x86-64-posix \
      git \
      meson \
      mingw-w64 \
      mingw-w64-tools \
      nasm \
      ninja-build \
      pkg-config \
 && rm -rf /var/lib/apt/lists/*

COPY scripts/mingw64.cmake scripts/mingw-meson.conf /opt/mingw/

ENV DEPS_PREFIX=/opt/deps
ENV STATIC_LDFLAGS="-static -static-libgcc -static-libstdc++"

# git-dep <tag> <url> <dir>: shallow clone with submodules
COPY --chmod=0755 <<'EOF' /usr/local/bin/git-dep
#!/bin/sh
set -eu
git clone --depth 1 --shallow-submodules --recurse-submodules -b "$1" "$2" "$3"
EOF

# cmake-dep <src> [cmake args...]: configure, build, install into $DEPS_PREFIX, clean up
COPY --chmod=0755 <<'EOF' /usr/local/bin/cmake-dep
#!/bin/sh
set -eu
src="$1"
shift
bld="/tmp/build-$(basename "$src")"
cmake -GNinja -S "$src" -B "$bld" \
  -DCMAKE_TOOLCHAIN_FILE=/opt/mingw/mingw64.cmake \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_VERBOSE_MAKEFILE=OFF \
  -DCMAKE_PREFIX_PATH="$DEPS_PREFIX/lib/cmake;$DEPS_PREFIX/lib;$DEPS_PREFIX" \
  -DCMAKE_MODULE_PATH="$DEPS_PREFIX/lib/cmake;$DEPS_PREFIX/lib;$DEPS_PREFIX" \
  -DCMAKE_INSTALL_PREFIX="$DEPS_PREFIX" \
  -DBUILD_SHARED_LIBS=OFF \
  -DCMAKE_EXE_LINKER_FLAGS="$STATIC_LDFLAGS" \
  -DZLIB_USE_STATIC_LIBS=ON \
  "$@"
cmake --build "$bld"
cmake --install "$bld"
rm -rf "$bld" "$src"
EOF

WORKDIR /tmp/src

FROM toolchain AS deps

RUN curl -fsSLo libressl.tar.gz https://ftp.openbsd.org/pub/OpenBSD/LibreSSL/libressl-4.3.3.tar.gz \
 && echo "ff97c432457f349e6ba3d416ab903bc7468f1436f0f32efe5fff808de292c7b8  libressl.tar.gz" | sha256sum -c - \
 && mkdir libressl && tar xf libressl.tar.gz --strip-components=1 -C libressl && rm libressl.tar.gz \
 && cmake-dep libressl -DLIBRESSL_APPS=OFF -DLIBRESSL_TESTS=OFF

RUN git-dep v1.3.1 https://github.com/madler/zlib.git zlib \
 && cmake-dep zlib -DZLIB_BUILD_EXAMPLES=OFF

RUN git-dep json-c-0.18-20240915 https://github.com/json-c/json-c.git json-c \
 && cmake-dep json-c -DBUILD_APPS=OFF -DBUILD_TESTING=OFF -DBUILD_STATIC_LIBS=ON

RUN git-dep release-3.2.28 https://github.com/libsdl-org/SDL.git SDL \
 && cmake-dep SDL -DSDL_TEST=OFF -DSDL_TESTS=OFF -DSDL_STATIC_PIC=ON

RUN git-dep release-3.2.2 https://github.com/libsdl-org/SDL_ttf.git SDL_ttf \
 && cmake-dep SDL_ttf \
      -DSDLTTF_HARFBUZZ=ON \
      -DSDLTTF_FREETYPE=ON \
      -DSDLTTF_VENDORED=ON \
      -DFT_DISABLE_ZLIB=OFF \
      -DSDLTTF_SAMPLES=OFF \
      -DSDLTTF_PLUTOSVG=OFF

RUN git-dep release-3.2.4 https://github.com/libsdl-org/SDL_image.git SDL_image \
 && cmake-dep SDL_image -DSDLIMAGE_SAMPLES=OFF -DSDLIMAGE_DEPS_SHARED=OFF

RUN git-dep v1.0.29-0 https://github.com/libusb/libusb-cmake.git libusb-cmake \
 && cmake-dep libusb-cmake \
      -DLIBUSB_BUILD_EXAMPLES=OFF \
      -DLIBUSB_BUILD_TESTING=OFF \
      -DLIBUSB_ENABLE_DEBUG_LOGGING=OFF

RUN git-dep v2.0.3 https://github.com/mstorsjo/fdk-aac.git fdk-aac \
 && cmake-dep fdk-aac -DBUILD_PROGRAMS=OFF

RUN git-dep v1.6 https://gitlab.xiph.org/xiph/opus.git opus \
 && cmake-dep opus -DOPUS_BUILD_SHARED_LIBRARY=OFF

# No LTO: mingw-meson.conf archives with plain ar, which drops the LTO symbol
# index and the static link fails ("plugin needed to handle lto object").
RUN git-dep v2.6.0 https://github.com/cisco/openh264.git openh264 \
 && meson setup --cross-file /opt/mingw/mingw-meson.conf \
      -Dprefix="$DEPS_PREFIX" \
      -Db_pie=true \
      -Db_lto=false \
      -Dbuildtype=release \
      -Dtests=disabled \
      -Ddefault_library=static \
      -Dcpp_link_args="$STATIC_LDFLAGS" \
      -Dcpp_args="$STATIC_LDFLAGS" \
      /tmp/build-openh264 openh264 \
 && ninja -C /tmp/build-openh264 \
 && ninja -C /tmp/build-openh264 install \
 && rm -rf /tmp/build-openh264 openh264

# Launcher that sends WLog output to a file next to the exe (<pid>.log).
# WLOG_LEVEL set by the caller wins over the WARN default.
RUN mkdir -p /opt/launchers \
 && printf '%s\r\n' \
      '@echo off' \
      'setlocal' \
      'set "WLOG_APPENDER=file"' \
      'set "WLOG_FILEAPPENDER_OUTPUT_FILE_PATH=%~dp0."' \
      'if not defined WLOG_LEVEL set "WLOG_LEVEL=WARN"' \
      'start "" "%~dp0sdl-freerdp.exe" %*' \
      > /opt/launchers/sdl-freerdp.bat

# build-freerdp: configure and build FreeRDP from /src in /build,
# put the stripped client and its launcher into /out.
COPY --chmod=0755 <<'EOF' /usr/local/bin/build-freerdp
#!/bin/sh
set -eu
SRC="${SRC:-/src}"
BUILD="${BUILD:-/build}"
OUT="${OUT:-/out}"

cmake -GNinja -S "$SRC" -B "$BUILD" \
  -DCMAKE_TOOLCHAIN_FILE=/opt/mingw/mingw64.cmake \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_VERBOSE_MAKEFILE=OFF \
  -DCMAKE_PREFIX_PATH="$DEPS_PREFIX/lib/cmake;$DEPS_PREFIX/lib;$DEPS_PREFIX" \
  -DCMAKE_MODULE_PATH="$DEPS_PREFIX/lib/cmake;$DEPS_PREFIX/lib;$DEPS_PREFIX" \
  -DCMAKE_INSTALL_PREFIX="$BUILD/install" \
  -DBUILD_SHARED_LIBS=OFF \
  -DCMAKE_EXE_LINKER_FLAGS="$STATIC_LDFLAGS" \
  -DZLIB_USE_STATIC_LIBS=ON \
  -DBUILD_TESTING=OFF \
  -DWITHOUT_WINPR_3x_DEPRECATED=ON \
  -DWITHOUT_FREERDP_3x_DEPRECATED=ON \
  -DWITH_MANPAGES=OFF \
  -DWITH_SERVER=OFF \
  -DWITH_SHADOW=OFF \
  -DWITH_PROXY=OFF \
  -DWITH_PLATFORM_SERVER=OFF \
  -DWITH_SAMPLE=OFF \
  -DWITH_WINPR_TOOLS=OFF \
  -DUSE_UNWIND=OFF \
  -DWITH_WIN_CONSOLE=OFF \
  -DWITH_CLIENT_WINDOWS=OFF \
  -DWITH_CLIENT_SDL2=OFF \
  -DWITH_CLIENT_SDL3=ON \
  -DWITH_SDL_LINK_SHARED=OFF \
  -DSDL_USE_COMPILED_RESOURCES=ON \
  -DWITH_SDL_IMAGE_DIALOGS=ON \
  -DWITH_SIMD=ON \
  -DWITH_MEDIA_FOUNDATION=ON \
  -DWITH_OPENH264=ON \
  -DWITH_FFMPEG=OFF \
  -DWITH_SWSCALE=OFF \
  -DWITH_OPUS=ON \
  -DWITH_FDK_AAC=ON \
  -DWITH_LIBRESSL=ON \
  -DWITH_JSONC_REQUIRED=ON \
  -DWITH_AAD=OFF \
  -DWITH_WEBVIEW=OFF \
  -DCHANNEL_PRINTER_CLIENT=OFF \
  -DCHANNEL_SMARTCARD_CLIENT=OFF \
  "$@"
cmake --build "$BUILD"
cmake --install "$BUILD"

mkdir -p "$OUT"
x86_64-w64-mingw32-strip -o "$OUT/sdl-freerdp.exe" "$BUILD/install/bin/sdl-freerdp.exe"
cp /opt/launchers/sdl-freerdp.bat "$OUT/"
echo "sdl-freerdp.exe imports:"
x86_64-w64-mingw32-objdump -p "$OUT/sdl-freerdp.exe" | sed -n 's/^\s*DLL Name: /  /p' | sort -u
ls -l "$OUT"
EOF

WORKDIR /

FROM deps AS build
COPY . /src
RUN build-freerdp

FROM scratch AS artifacts
COPY --from=build /out/ /
