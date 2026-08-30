Welcome to the **FV-AED** wiki! This wiki provides technical information about working with this
repository — obtaining and installing the compiled plugin, configuring the water quality setup,
and building the source.

For more information about the science that underpins FV-AED we recommend the e-book describing
the [AED water quality model](https://aquaticecodynamics.github.io/aed-science/). For the host
hydrodynamic model, see [TUFLOW FV](https://www.tuflow.com/products/tuflow-fv/).

> [!IMPORTANT]
> **This repository is the AED plugin, not TUFLOW FV.**
>
> TUFLOW FV is proprietary software developed and distributed separately by
> [BMT](https://www.tuflow.com/products/tuflow-fv/). What is provided here is the open-source AED
> library, built against TUFLOW FV's external-module interface. You supply the hydrodynamic model;
> this supplies the water quality.

> [!NOTE]
> **Current status: FV-AED 3.0.0, pre-release, built for TUFLOW FV 2025.2.**
>
> This repository is up to date with the AED 3 source line, and the binaries published here are
> built from it. There is not yet a tagged 3.0.0 release, so configuration options and output
> variables may still change. See the
> [repository README](https://github.com/AquaticEcoDynamics/fv-aed#release-status) for the full
> release status.
>
> The plugin is built against a specific TUFLOW FV release. Plugin and host versions must match —
> see [Downloading the plugin](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Downloading-the-plugin).
