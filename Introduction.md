**FV-AED** is the [AED](https://aquaticecodynamics.github.io/aed-science/) water quality modelling
library compiled as an external plugin for **TUFLOW FV**, the 3D flexible-mesh finite-volume
hydrodynamic model developed by [BMT](https://www.tuflow.com/products/tuflow-fv/).

AED does not compute hydrodynamics itself. It is a library of biogeochemical and ecological
process modules — oxygen, carbon, nitrogen, phosphorus, organic matter, phytoplankton,
zooplankton, pathogens, geochemistry, sediment diagenesis, macrophytes and bivalves, among others
— which are driven by a host model that supplies transport, mixing, temperature and light. The
same AED configuration can therefore be moved between host models with little or no change; FV-AED
is the TUFLOW FV coupling.

## How the coupling is put together

```
        TUFLOW FV  (host hydrodynamics, licensed separately by BMT)
             |
             |  external-module interface
             v
        libaed-fv     coupling layer
             |
        libaed-api    AED standard host-model interface
             |
   +---------+---------+-----------+
   |                   |           |
libaed-water     libaed-benthic  libaed-demo
```

- **`libaed-fv`** translates between TUFLOW FV's external-module interface and AED's standard
  interface. It is the only part of the stack specific to TUFLOW FV.
- **`libaed-api`** is the host-model interface shared by every AED coupling, and is what makes a
  configuration portable between hosts.
- **`libaed-water`**, **`libaed-benthic`** and **`libaed-demo`** are the process modules
  themselves, and are common to all AED couplings.

Because only `libaed-fv` is host-specific, work on the science modules benefits every coupled
model at once.

## What gets built

The build produces three shared libraries, which TUFLOW FV loads through its external-module
interface:

| Library | Provides |
|---|---|
| `libtuflowfv_external_wq` | Water quality — the AED modules |
| `libtuflowfv_external_turb` | Turbulence closure |
| `libtuflowfv_external_wave` | Wave calculations |

The water quality library is the substantial one; the turbulence and wave libraries are small
companions built from the same source tree.

## Related couplings

AED is coupled to several host models, each with its own entry repository:

| Coupled model | Host hydrodynamics | Typical use |
|---|---|---|
| [GLM-AED](https://github.com/AquaticEcoDynamics/glm-aed) | GLM (1D) | Lakes, reservoirs, ponds, wetlands |
| **FV-AED** (this repository) | TUFLOW FV (3D finite volume) | Estuaries, coasts, rivers, floodplains |
| ELCOM-AED | ELCOM (3D structured) | Stratified lakes, reservoirs and coasts |
| SCHISM-AED | SCHISM (3D unstructured) | Cross-scale river–estuary–ocean systems |

## Licensing

The code in this repository is released under GPL-3.0. TUFLOW FV itself is proprietary software
and is licensed separately by BMT — obtaining and licensing the host model is not covered by this
repository.
