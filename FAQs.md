## Is this TUFLOW FV?

No. This repository provides **AED**, the water quality library, packaged as an external plugin for
TUFLOW FV. You need TUFLOW FV itself as well — it is developed and distributed by BMT, and is
available from [tuflow.com](https://www.tuflow.com/products/tuflow-fv/). Questions about the
hydrodynamic model, its control files, licensing or its output formats should go to BMT.

## Do I need to buy a license for the AED plugin?

No. AED is distributed under the GNU General Public License and is free of charge. The plugin
binaries published here are pre-compiled and ready to use. Note that this says nothing about
TUFLOW FV itself, which is licensed separately by BMT.

## Which version of TUFLOW FV does the plugin work with?

The current plugin is built for **TUFLOW FV 2025.2**. The plugin and the host model are compiled
against a shared interface, so a plugin built for one release is not guaranteed to load into
another. If you are running a different version of TUFLOW FV, see
[Downloading the plugin](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Downloading-the-plugin)
for how the packages are matched to host versions.

## Why are there three libraries and do I need all of them?

The package contains `libtuflowfv_external_wq` (the AED water quality coupling),
`libtuflowfv_external_turb` (turbulence) and `libtuflowfv_external_wave` (waves). They are
installed together because TUFLOW FV resolves them from the same library path at load time. See
[Installing and running](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Installing-and-running).

## Where can I download some example simulations?

Example simulations will be published in the
[`fv-examples`](https://github.com/AquaticEcoDynamics/fv-aed/tree/main/fv-examples) folder of this
repository. That folder is currently a placeholder — a worked example is being prepared.

In the meantime, the [AED science e-book](https://aquaticecodynamics.github.io/aed-science/)
documents the AED module set and its configuration, and BMT provide TUFLOW FV tutorials.

## What is `libfvaed2`?

`libfvaed2` is the older, AED2-era name for this plugin. Packages named `libaed-fv` or
`tuflowfv_external_wq` are the current AED 3.x line. If you have an older simulation set up against
`libfvaed2`, its configuration will need review before it will run against the current plugin.

## What does the `+` in a package name mean?

A `+` marks an **AED+** build, which includes additional modules that are under development or not
publicly released — `libaed-dev`, `libaed-riparian` and `libaed-light`. AED+ artefacts are not
published in this repository; see
[Getting FV-AED+](https://github.com/AquaticEcoDynamics/fv-aed#getting-fv-aed-also-termed-aed) in
the repository README.

## Can I move an AED configuration between models?

Largely, yes. The `aed.nml` configuration and its supporting database files are the same in form
across all AED couplings, so a module set-up developed for GLM-AED, ELCOM-AED or SCHISM-AED
translates to TUFLOW FV. What does *not* carry across is the host model side — the grid, the
boundary conditions and the control file that declares the water quality variables are specific to
each host.

## Do I need an Intel compiler to use the plugin?

Only if you are building it yourself. The published binaries require no compiler. If you are
building from source, an Intel Fortran compiler is currently required — see
[Compiling the code](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Compiling-the-code).

## Where do I ask a question that is not answered here?

Use the [Discussions](https://github.com/AquaticEcoDynamics/fv-aed/discussions) board for questions
about configuring or running AED, and
[Issues](https://github.com/AquaticEcoDynamics/fv-aed/issues) for suspected bugs in the plugin.
Questions about TUFLOW FV itself should go to BMT.
