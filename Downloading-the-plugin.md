Release of the latest stable and development plugin libraries (*binaries*) is via this GitHub
repository.

> [!IMPORTANT]
> The binaries currently published here are **FV-AED 3.0.0**, built from the AED 3.x source line
> against **TUFLOW FV 2025.2**. This is a **pre-release** state: there is not yet a tagged 3.0.0
> release, and configuration options may still change. See the
> [repository README](https://github.com/AquaticEcoDynamics/fv-aed#release-status) for the current
> release status.

## Downloading a binary

For users who only need the compiled plugin, it can be downloaded without cloning the full
repository (which includes the source code). In this case:

1. Navigate to the [binaries](https://github.com/AquaticEcoDynamics/fv-aed/tree/main/binaries) folder,
2. Go to the subdirectory for your operating system (and OS version), and
3. Click on the relevant file, then click the "*download*" button on the right.

The binaries are organised by platform:

| Platform | Location | Format |
|---|---|---|
| Linux | [`binaries/ubuntu`](https://github.com/AquaticEcoDynamics/fv-aed/tree/main/binaries/ubuntu) | `.deb` package and `.tar.gz`, in a folder per Ubuntu release — `20.04`, `24.04`, `26.04` |
| Windows | [`binaries/windows`](https://github.com/AquaticEcoDynamics/fv-aed/tree/main/binaries/windows) | `.zip`, named by version (e.g. `tuflowfv_external_wq_3.0.0.zip`) |

Binaries for older plugin versions are retained alongside the current one, so check the version
number in the filename before downloading.

> [!NOTE]
> `binaries/ubuntu/20.04` is retained for legacy use and is no longer refreshed. The `24.04` and
> `26.04` folders are rebuilt by CI on every push to `main`.

## Matching the plugin to your TUFLOW FV version

The plugin is compiled against a specific TUFLOW FV release and the two must be compatible. The
current package targets **TUFLOW FV 2025.2**.

If you are running an older TUFLOW FV, do not use the current build — take a matching older plugin
from the [releases](https://github.com/AquaticEcoDynamics/fv-aed/releases) section, or from the
older files retained in the `binaries` tree.

## The `libaed_fv_latest` folder

Each current Ubuntu folder also contains a `libaed_fv_latest` directory. This holds the current
build already unpacked and is self-contained:

```
libaed_fv_latest/
├── tuflowfv_libaed          # launcher script
└── libaed-tfv/
    ├── libtuflowfv_external_wq.so   -> libtuflowfv_external_wq.so.1
    ├── libtuflowfv_external_wq.so.1
    ├── libtuflowfv_external_turb.so -> libtuflowfv_external_turb.so.1
    ├── libtuflowfv_external_turb.so.1
    ├── libtuflowfv_external_wave.so -> libtuflowfv_external_wave.so.1
    └── libtuflowfv_external_wave.so.1
```

This is the most convenient form for running the model — see
[Installing and running](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Installing-and-running).

## What is in each package

| Package | Contents |
|---|---|
| `libaed-tfv_<version>-0_amd64.deb` | The three libraries plus the `tuflowfv_libaed` launcher, for system installation |
| `libtuflowfv_external_wq_<version>.tar.gz` | The water quality library only, as `.so`, `.so.3` and `.so.3.0.0` |
| `tuflowfv_external_wq_<version>.zip` (Windows) | `tuflowfv_external_wq.dll`, together with build artefacts from the Windows build |

## Older versions

Older releases are available from the
[releases](https://github.com/AquaticEcoDynamics/fv-aed/releases) section of this repository, and
older binaries remain in the `binaries` tree alongside the current ones. For users seeking older
bundles of the code — for example for compatibility with a prior TUFLOW FV version — please visit
the AED [releases](https://github.com/AquaticEcoDynamics/releases) repository.

Note that FV-AED 2.x binaries correspond to the earlier AED 2 line and the archived
[`libfvaed2`](https://github.com/AquaticEcoDynamics/libfvaed2) coupling library, which is no longer
developed.
