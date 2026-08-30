This page covers obtaining the **source code**. If you only need the ready-to-use compiled plugin,
see [Downloading the plugin](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Downloading-the-plugin)
instead.

## Cloning the bundle

The source is assembled from linked sub-modules, so a plain `git clone` will leave the `fv-source`
subdirectories empty. The `--recurse-submodules` argument is required:

```
git clone --recurse-submodules https://github.com/AquaticEcoDynamics/fv-aed.git
```

To clone a particular tagged release:

```
git clone --recurse-submodules -b v2.2.5 https://github.com/AquaticEcoDynamics/fv-aed.git
```

If you have already cloned without sub-modules, populate them with:

```
git submodule update --init --recursive
```

## What you get

The `fv-source` directory contains the build scripts and the following sub-modules:

| Sub-module | Role |
|---|---|
| [`libaed-fv`](https://github.com/AquaticEcoDynamics/libaed-fv) | Coupling layer between TUFLOW FV and AED |
| [`libaed-api`](https://github.com/AquaticEcoDynamics/libaed-api) | AED standard host-model interface |
| [`libaed-water`](https://github.com/AquaticEcoDynamics/libaed-water) | AED water column modules |
| [`libaed-benthic`](https://github.com/AquaticEcoDynamics/libaed-benthic) | AED benthic modules |
| [`libaed-demo`](https://github.com/AquaticEcoDynamics/libaed-demo) | AED demonstration modules |

Alongside them are the build scripts `build_aed-fv.sh` and `build_aed-fv.bat`, the shared build
configuration `build_env.inc` and `build_aedlibs.inc`, and `clean.sh`.

To build what you have downloaded, see
[Compiling the code](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Compiling-the-code).

To update sub-modules to newer commits, see
[Updating existing submodule state](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Updating-existing-submodules).
