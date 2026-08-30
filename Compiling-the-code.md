> [!NOTE]
> This page is a stub. The build options below are taken from `build_aed-fv.sh` in the source, but
> the prerequisite lists and platform-specific notes still need to be written.

There are two ways to obtain and build the plugin source, depending on whether you want a stable
build or are working on the development versions.

| | Entry point | Use when |
|---|---|---|
| **1** | **This repository** (`fv-aed`) | You want to build the stable, released FV-AED bundle |
| **2** | **`AED_Tools`** / **`AED_Tools_Private`** | You are developing the model, or need the development source trees and "plus" modules |

Most users want option 1 — or, more likely, do not need to build at all and should simply
[download the plugin](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Downloading-the-plugin).

<br>

## 1. Building from this repository (stable)

This repository carries the source as a fixed set of sub-module commits, so it builds a known,
reproducible version of the plugin. Once you have
[downloaded the code](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Downloading-the-code),
build from the `fv-source` directory:

```
cd fv-source
./build_aed-fv.sh
```

On Windows, use `build_aed-fv.bat`.

An **Intel Fortran compiler is required**. Pass `--ifx` to use the newer `ifx` compiler in place of
`ifort`; this is what the automated build does.

Automated builds of this repository are performed by the GitHub Actions workflow at
`.github/workflows/compile.yml`, which is the authoritative reference for a known-good build
environment. It builds on Ubuntu 24.04, Ubuntu 26.04 and Windows.

### Build options

`build_aed-fv.sh` accepts the following arguments:

| Option | Purpose |
|---|---|
| `--help` | List available options |
| `--ifx` | Use the newer Intel Fortran compiler |
| `--debug` | Build with debugging symbols |
| `--with-checks` | Add compiler flags to check array bounds |
| `--with-aed-plus` / `--without-aed-plus` | Build with or without the additional AED "plus" modules |
| `--with-lib` / `--without-lib` | Build the library as well (default: without) |
| `--single` | Build single precision version (obsolete) |
| `--static` | Build a static library instead (obsolete) |

Build configuration is otherwise controlled by `build_env.inc` and `build_aedlibs.inc` in
`fv-source`. Use `clean.sh` to remove build artefacts.

The version built is taken from `FV_AED_VERS` in `libaed-fv/src/fv_aed.F90`, and is what appears in
the resulting artefact names.

<br>

## 2. Building via AED_Tools (development)

For users working on the model rather than simply running it,
[`AED_Tools`](https://github.com/AquaticEcoDynamics/AED_Tools) is the preferred starting point.
Rather than carrying the source itself, it provides scripts that fetch and update the source trees
directly from their own repositories — so you work against live development branches rather than
the pinned sub-module state in this repository.

`AED_Tools` provides `fetch_sources.sh` to download or update the source trees, build scripts for
each supported model including `build_aed-fv.sh`, shared build configuration, and scripts under
`admin` to help track changes across the source trees.

> [!IMPORTANT]
> `fetch_sources` uses SSH to reach GitHub, so it will only work once you have set up an SSH key on
> your GitHub account.

**`AED_Tools_Private`** is the equivalent repository for AED internal use. It additionally supports
the "plus" versions of the software. Access is available to members of the AED community.

Use this route if you need to build development versions, work across more than one AED-coupled
model, or contribute changes back to the source repositories.

<br>

## Still to document

- The prerequisite packages for each supported platform.
- Which Intel compiler versions are currently known to work, and known-bad combinations.
- Whether a non-Intel compiler can be used, and what breaks if so.
- Building on Windows in detail, including the Visual Studio project arrangement.
- How the turbulence and wave libraries are produced — they are shipped from `libaed-fv/bin` rather
  than compiled by `build_aed-fv.sh`.
