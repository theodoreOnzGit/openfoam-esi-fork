# Prebuilt OpenFOAM-v2506 shared objects and driver

Built from upstream tag `OpenFOAM-v2506` (`615aae61d7e95e110ca842ca105c799d10f59178`)
on Ubuntu 24.04 x86_64 with GCC 13:

- `WM_MPLIB=dummy` (no MPI)
- `WM_COMPILE_OPTION=Opt` (`-O3`)
- `WM_LABEL_SIZE=32`
- `WM_PRECISION_OPTION=DP`

## Layout (`linux64GccDPInt32Opt/`)

- `lib/libOpenFOAM.so`
- `lib/libOSspecific.so`, `lib/libOSspecific.o`
- `lib/dummy/libPstream.so`
- `lib/libfileFormats.so`
- `lib/libsurfMesh.so`
- `lib/libmeshTools.so`
- `lib/libfiniteVolume.so`
- `lib/libspecie.so`
- `lib/libthermophysicalProperties.so`
- `lib/libcompressibleTransportModels.so`
- `lib/libfluidThermophysicalModels.so`
- `lib/libturbulenceModels.so`
- `lib/libcompressibleTurbulenceModels.so` *(built with pruned `LIB_LIBS`: omits `radiationModels`, `solidThermo`, `solidSpecie`)*
- `bin/rhoPimpleDump` *(gh:#1363 row 3a `rhoPimpleFoam` dump driver)*

Note: `libfiniteVolume.so` is ~48 MB; total size is ~112 MB. All files are under
GitHub's 100 MB per-file limit.
