## Duckstation

- download from https://www.duckstation.org/libretro/duckstation_libretro_linux_aarch64.zip 
- unzip and pop the .so file in /lakka/storage/cores
- RA options:
    - turn audio driver to alsathread (this breaks dock support)
    - video driver to vulkan
- core options:
    - gpu renderer to vulkan
    - internal resolution to 3x
    - texture filtering to bilinear
    - pgxp geometry correction on
- enjoy