# Universal Ren'Py Build (6.99.12.4)

Build Ren'Py **6.99.12.4** (`6.99.12.4.2187`) RAPT Android DLC (with **16K page alignment** and 64-bit ABI support) and Linux SDK entirely from source.

## Why Hybrid 6.99.12 + 7.3.5 Toolchain

- Ren'Py `6.99.12.4.2187` predates `renpy-build`, and its original `rapt` only supported 32-bit `armeabi`/`x86`, `android-9`, `gnustl_static`, and Apache Ant.
- `rapt` (`renpy-7.3.5.606`) and `renpy-deps` (`renpy-7.3.5.606`) share the exact same underlying C/Python dependency stack (Python 2.7.2 / 2.7.10, SDL2 2.0.4, FFmpeg 3.0, FreeType 2.4.11, fribidi 0.19.2) while adding `arm64-v8a` / `armeabi-v7a` / `x86_64`, `android-21`, `c++_shared`, Gradle `prototype` layout, bundled OpenSSL 1.0.2m, and 16K page alignment support.

## Quick Start (Ubuntu 22.04)

### System Dependencies

```bash
sudo apt-get install -y \
  build-essential ccache patchelf curl unzip \
  libgl1-mesa-dev libglu1-mesa-dev \
  libasound2-dev libpulse-dev \
  libx11-dev libxext-dev libxrandr-dev libxi-dev libxfixes-dev \
  libxcursor-dev libxss-dev libxinerama-dev libxxf86vm-dev \
  libxmu-dev \
  libdbus-1-dev libudev-dev \
  python2 python2-dev \
  xvfb nasm yasm
```

### Build

```bash
# Build Linux SDK + RAPT DLC (16K aligned)
make all

# Individual targets
make lib-only     # lib/linux-x86_64 only
make sdk          # SDK zip + tar.bz2
make rapt-native  # RAPT native .so only (arm64-v8a, armeabi-v7a, x86_64)
make dist-rapt    # RAPT DLC zip
```

Outputs are written to `output/`:
- `renpy-6.99.12.4-rapt.zip`
- `renpy-6.99.12.4-sdk.zip` / `renpy-6.99.12.4-sdk.tar.bz2`

## Patch Summary

```
patches/
├── rapt/
│   ├── 0001-Add-16K-page-alignment-support-for-Google-Play.patch
│   ├── 0002-Fix-build-compatibility-with-NDK-r19c-clang.patch
│   └── 0003-Add-DT_SONAME-to-libpymodules.so-for-dlopen-compat.patch
├── renpy/
│   ├── 0001-Fix-distribute.py-hardcoded-paths-for-portable-build.patch
│   ├── 0002-Fix-launcher-options.rpy-hardcoded-Mac-signing-paths.patch
│   ├── 0003-Skip-missing-platform-binaries-in-distribute-add_pyt.patch
│   ├── 0004-Rename-IMG_SavePNG-to-avoid-SDL2_image-symbol-clash.patch
│   ├── 0005-Use-posix_memalign-instead-of-memalign-in-ffmedia.patch
│   └── 0006-Fix-bint-default-value-for-Cython-0.29.patch
└── renpy-deps/
    ├── 0001-Fix-macOS-modern-SDK-and-toolchain-compatibility.patch
    └── 0002-Fix-norm_source.py-Python-2-3-compatibility.patch
```

## CI/CD

`.github/workflows/build.yml` runs on `ubuntu-24.04` inside an `ubuntu:22.04` container for `v*` tag pushes and manual `workflow_dispatch`, producing and publishing both the RAPT DLC and Linux SDK artifacts.

## Dependency Versions

| Component   | Version             | Source / Tag              |
| ----------- | ------------------- | ------------------------- |
| Ren'Py      | 6.99.12.4.2187      | `6.99.12.4.2187`          |
| pygame_sdl2 | 2.1.0               | `renpy-6.99.12.4.2187`    |
| RAPT        | 7.3.5.606           | `renpy-7.3.5.606`         |
| renpy-deps  | 7.3.5.606           | `renpy-7.3.5.606`         |
| Python      | 2.7.10 (host) / 2.7.2 (Android) | source build  |
| SDL2 / FFmpeg | 2.0.4 / 3.0       | source build              |
| Cython      | 0.29.36             | PyPI                      |
| Android NDK | r19c (19.2.5345600) | sdkmanager / direct zip   |
