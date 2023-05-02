
Continuous integration is used to build `Docker` images, `AppImage`s,
cross-compile and perform tests for all commits. 

`Docker` build artifacts may be available [here](https://halclark.ca/ci/).
Additional build environments and `AppImage` portability are tested with
`GitHub` and `GitLab` CI pipelines; build artifacts are available
[here](https://gitlab.com/hdeanclark/DICOMautomaton/-/pipelines).

Direct links for the latest build artifacts:

  - [`Arch Linux`](https://gitlab.com/hdeanclark/DICOMautomaton/builds/artifacts/master/download?job=build_ci_arch)
  - [`Debian OldStable`](https://gitlab.com/hdeanclark/DICOMautomaton/builds/artifacts/master/download?job=build_ci_debian_oldstable)
  - [`MXE` (i.e., `Windows` executables)](https://gitlab.com/hdeanclark/DICOMautomaton/builds/artifacts/master/download?job=cross_compile_mxe)
  - [`MacOS`](https://gitlab.com/hdeanclark/DICOMautomaton/builds/artifacts/master/download?job=build_ci_macos)

**Note that all CI artifacts are not optimized and core functionality may be missing.**

