> [!NOTE]
> This page is a stub.

Model output is written by **TUFLOW FV**, not by the AED plugin. AED contributes additional state
variables to the simulation, and these are written alongside the hydrodynamic variables in TUFLOW
FV's own output files and in whatever output format the control file selects.

This means:

- The output file formats, the commands controlling what is written and how often, and the
  post-processing tools are all part of TUFLOW FV. See
  [TUFLOW FV](https://www.tuflow.com/products/tuflow-fv/) for that documentation.
- What each AED variable *means* — its units, its definition and the process that generates it —
  is documented in the [AED science e-book](https://aquaticecodynamics.github.io/aed-science/).

This differs from [GLM-AED](https://github.com/AquaticEcoDynamics/glm-aed), where the model writes
its own NetCDF and CSV output and the
[GLM-AED wiki](https://github.com/AquaticEcoDynamics/glm-aed/wiki) documents those files variable
by variable.

## Still to document

- How AED variable names appear in TUFLOW FV output, and any name mapping between the AED
  internal names and the output names.
- Which AED diagnostic variables are available for output, and how they are requested.
- Worked post-processing examples once
  [`fv-examples`](https://github.com/AquaticEcoDynamics/fv-aed/tree/main/fv-examples) is populated.
