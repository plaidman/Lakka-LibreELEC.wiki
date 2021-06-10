## Duckstation (psx)
- download from https://www.duckstation.org/libretro/duckstation_libretro_linux_aarch64.zip 
- unzip and pop the .so file in /lakka/storage/cores
- RA options:
    - turn audio driver to alsathread
        - this breaks dock support but it's necessary for full speed
    - video driver to vulkan
    - most games run with stock or 1.2ghz
- core options:
    - gpu renderer to vulkan
    - internal resolution to 3x
    - texture filtering to bilinear
    - pgxp geometry correction on


## MelonDS (nds)
- RA options:
    - pulse audio is fine
    - threaded video on
    - bilinear filter on
    - start with 1.5ghz OC and add as necessary
- core options:
    - threaded software renderer enabled
    - JIT enabled
    - JIT block size 32
    - opengl renderer disabled
    - 1x internal resolution


## YabaSanshiro (saturn)
- RA options:
    - pulse audio is fine
    - threaded video on
    - vsync off
    - bilinear filter on
    - 1.2-1.5 ghz OC