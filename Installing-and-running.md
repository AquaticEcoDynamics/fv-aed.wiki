This page covers putting the plugin in place and running TUFLOW FV with it. It assumes you already
have a licensed TUFLOW FV installation — see
[TUFLOW FV](https://www.tuflow.com/products/tuflow-fv/) for the host model itself.

> [!IMPORTANT]
> The plugin and the host model must be version-compatible. The current build targets
> **TUFLOW FV 2025.2**. See
> [Downloading the plugin](https://github.com/AquaticEcoDynamics/fv-aed/wiki/Downloading-the-plugin).

## Linux

### Option 1 — install the package

Install the `.deb` from the folder matching your Ubuntu release:

```
sudo dpkg -i libaed-tfv_3.0.0-0_amd64.deb
```

This places the three plugin libraries under `/usr/local/lib/libaed-tfv/` and the `tuflowfv_libaed`
launcher in `/usr/local/bin/`.

### Option 2 — use the unpacked folder

Download the `libaed_fv_latest` directory from the `binaries` tree. It is self-contained: the
launcher resolves the library location relative to its own path, so the folder can be placed
anywhere as long as `tuflowfv_libaed` and `libaed-tfv/` stay together.

### Running

Run the model through the `tuflowfv_libaed` launcher rather than calling the TUFLOW FV executable
directly:

```
tuflowfv_libaed my_model.fvc
```

The launcher is a small shell script that sets up the environment and then hands off to TUFLOW FV:

```bash
export AED_DIR=$(dirname $(realpath "$0"))
EXTRA_PATH=${EXTRA_PATH:-/usr/local/lib}/tuflowfv-2025.2
export LD_LIBRARY_PATH=$AED_DIR/libaed-tfv:$EXTRA_PATH:$LD_LIBRARY_PATH
ulimit -s unlimited > /dev/null
/usr/local/bin/tuflowfv-2025.2/tuflowfv-2025.2 "$@"
```

Three things are worth knowing about it:

- It prepends the AED libraries to `LD_LIBRARY_PATH`, which is how TUFLOW FV finds the plugin.
- It expects TUFLOW FV to be installed at `/usr/local/bin/tuflowfv-2025.2/tuflowfv-2025.2`. If your
  installation is elsewhere, edit the last line of the script.
- It sets `ulimit -s unlimited`. AED uses a large amount of stack, and simulations can fail in
  non-obvious ways if the stack limit is left at its default.

The TUFLOW FV shared libraries are expected in `/usr/local/lib/tuflowfv-2025.2`. If yours are
somewhere else, set `EXTRA_PATH` before running:

```
EXTRA_PATH=/opt/mylibs tuflowfv_libaed my_model.fvc
```

## Windows

Download and unzip the `tuflowfv_external_wq_<version>.zip` archive from
[`binaries/windows`](https://github.com/AquaticEcoDynamics/fv-aed/tree/main/binaries/windows). The
plugin itself is `tuflowfv_external_wq.dll`; the other files in the archive are artefacts of the
Windows build and are not needed to run a simulation.

> [!NOTE]
> This section is a stub. How TUFLOW FV is pointed at the DLL on Windows still needs to be
> documented — see below.

## Still to document

- Where `tuflowfv_external_wq.dll` must be placed on Windows for TUFLOW FV to load it, and whether
  any path or environment configuration is required.
- The TUFLOW FV control file commands used to enable the external water quality module, and how
  the AED configuration files are referenced from it.
- Whether the turbulence and wave libraries require separate activation, or are loaded alongside
  the water quality library.
- Verifying a working installation — what a successful startup looks like in the model log.
- Any equivalent of the Linux stack-size requirement on Windows.
