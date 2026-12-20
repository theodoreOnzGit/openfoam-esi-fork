# OpenFOAM-v2506, linux64GccDPInt32Opt, built in a Claude Code cloud container

A limited build, made 2026-12-19/20 to serve as the bit-parity reference for
the `outram-foam-*` crates of `outram-park-backend` (gh:#2148). Only the
libraries and the three applications those tests run are built:
`blockMesh`, `checkMesh` and `pimpleFoam`.

- Source: OpenFOAM-v2506 (ESI), the same source as this repository's tree.
- WM_COMPILER=Gcc, WM_PRECISION_OPTION=DP, WM_LABEL_SIZE=32, WM_COMPILE_OPTION=Opt
- Compiler: gcc (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0
- OS: Ubuntu 24.04 (Linux 6.18, x86_64), Claude Code cloud container
- Third party: none (decomposition libraries are the `dummy/` stubs)

This is a separate build from `prebuilt/linux64GccDPInt32Opt/`; the two
must not be mixed (the same library names differ in content).
