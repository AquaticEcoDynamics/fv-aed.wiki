> [!NOTE]
> This page is a stub. The AED side of the configuration is described below and in the AED science
> e-book, but the TUFLOW FV control file syntax that links the two still needs to be written.

Water quality simulation is provided by the **AED** library, loaded by TUFLOW FV as an external
module. Configuration has two parts: the host model must be told to use the external water quality
module, and AED itself must be told which process modules to run and with what parameters.

## The AED configuration

The modules are enabled and parameterised in AED's own configuration file, conventionally
`aed.nml`, with supporting database files for phytoplankton, zooplankton and other group
definitions. This file is the same in form as for any other AED coupling, which is what allows a
configuration to be moved between host models.

The AED module set — what each module simulates, its parameters and its state variables — is
documented in the [AED science e-book](https://aquaticecodynamics.github.io/aed-science/). That is
the reference for the science and for the contents of `aed.nml`; this wiki does not duplicate it.

The AED libraries bundled here are:

- [`libaed-water`](https://github.com/AquaticEcoDynamics/libaed-water) — water column modules
- [`libaed-benthic`](https://github.com/AquaticEcoDynamics/libaed-benthic) — benthic modules
- [`libaed-demo`](https://github.com/AquaticEcoDynamics/libaed-demo) — demonstration modules
- [`libaed-api`](https://github.com/AquaticEcoDynamics/libaed-api) — the AED host-model interface
- [`libaed-fv`](https://github.com/AquaticEcoDynamics/libaed-fv) — the TUFLOW FV coupling layer

## AED+ modules

The **AED+** build adds further modules — `libaed-dev` (modules under active development),
`libaed-riparian` (riparian modules) and `libaed-light` (light and optics). AED+ builds are
distinguished by a `+` in the artefact name, for example `tuflowfv_external_wq+_3.0.0.zip`, and are
not published in this repository. See
[Getting FV-AED+](https://github.com/AquaticEcoDynamics/fv-aed#getting-fv-aed-also-termed-aed) in
the repository README.

## Still to document

- The TUFLOW FV control file commands that enable the external water quality module and point at
  the AED configuration file.
- How AED state variables are declared to TUFLOW FV as scalars, and how initial and boundary
  conditions are supplied for them.
- Guidance on the biogeochemical timestep relative to the hydrodynamic timestep.
- A minimal worked `aed.nml` for a TUFLOW FV application, and how to extend it.
- Which cases in [`fv-examples`](https://github.com/AquaticEcoDynamics/fv-aed/tree/main/fv-examples)
  demonstrate which module configurations, once examples are added.
