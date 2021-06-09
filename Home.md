## Duckstation (psx)
- download from https://www.duckstation.org/libretro/duckstation_libretro_linux_aarch64.zip 
- unzip and pop the .so file in /lakka/storage/cores
- RA options:
    - turn audio driver to alsathread (this breaks dock support)
    - video driver to vulkan
    - some games may require OC to 1.2ghz
- core options:
    - gpu renderer to vulkan
    - internal resolution to 3x
    - texture filtering to bilinear
    - pgxp geometry correction on

## MelonDS (nds)
- RA options:
    - threaded video on
    - games may need OC as high as 1.7ghz
    - ** TEST WITH OPENGL
- core options:
    - threaded software renderer
    - touch mode: touch
    - JIT enabled
    - JIT block size 32
    - ** TEST WITH OPENGL
