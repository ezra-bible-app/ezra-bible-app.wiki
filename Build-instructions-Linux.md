# Building on Linux

## Install dependencies

The following dependencies are valid for Debian/Ubuntu based distributions. Ezra Bible App has been successfully built for other distributions as well (Linux Mint 18, Debian 10, OpenSuse, CentOS). To see how the dependencies look like for your distribution, have a look at these Docker files [here](https://github.com/ezra-bible-app/ezra-bible-app-docker/tree/master/docker).

Install compiler/lib dependencies by running the following command:

```sh
sudo apt-get install build-essential npm nodejs libsqlite3-0 libcurl4-gnutls-dev zlib1g-dev libbz2-dev liblzma-dev pkg-config git cmake subversion
```

## Setup and build

1. Clone Ezra Bible App from git repo or unpack sources from release.
2. Install Ezra Bible App dependencies by running this command in the project directory: `npm install`.
3. Rebuild C/C++ dependencies by running this command in the project directory: `npm run rebuild`.

After performing these steps you can run Ezra Bible App by running this command in the project directory: `npm start`.

## Create a release directory

To create a release directory that contains all necessary files, run the following commands in the project directory:

```sh
npm run purge-build-artifacts
npm run package-linux
```

After running the above commands you will find a new directory `<project-dir>/release/ezra-bible-app-linux-x64`.
The application binary within that directory is named `ezra-bible-app`.

## Generate a package

Packaging instructions for other Linux package formats are not documented yet.

## Build a Flatpak (x86-64 and ARM64)

Install Docker, Flatpak, and the GdkPixbuf SVG loader on the build host and
configure Flathub as a user remote. On Ubuntu, the SVG loader is provided by
`librsvg2-common`; Flatpak needs it to validate the exported application icon.
x86-64 is the default and primary build target. Install its SDK and runtime,
then build:

```sh
flatpak install --user --arch=x86_64 flathub org.freedesktop.Sdk//25.08 org.freedesktop.Platform//25.08
bash build_scripts/linux/flatpak/build.sh
```

ARM64 is also a required build target. Use a native ARM64 host or configure
Docker's Linux ARM64 emulation (QEMU/binfmt) on an x86-64 host. Verify that
`docker run --rm --platform linux/arm64 node:22.22.2-bookworm uname -m`
prints `aarch64`. Install the ARM64 SDK and runtime, then select the architecture
explicitly:

```sh
flatpak install --user --arch=aarch64 flathub org.freedesktop.Sdk//25.08 org.freedesktop.Platform//25.08
bash build_scripts/linux/flatpak/build.sh --arch aarch64
```

If SELinux blocks the ARM64 emulator, try the probe with
`--security-opt label=disable` and set `EZRA_FLATPAK_DISABLE_BUILD_LABEL=1` for
the build. This opts out of SELinux labeling for the build container only; use
it with trusted sources.

The script builds from the current checkout in a Debian container for the
selected architecture (`x86_64` by default) and exports
`release/flatpak/ezra-bible-app-<arch>.flatpak`. Pass an output directory after
the optional `--arch` argument to override the location. The build needs
network access for npm, Electron and SWORD sources. It follows upstream's npm
dependency resolution and is not a byte-for-byte reproducible or Flathub build.
The launcher uses the Flatpak sandbox in place of Chromium's nested sandbox.

On a test machine with Flathub configured, install the matching bundle:

```sh
flatpak install --user ezra-bible-app-x86_64.flatpak
bash build_scripts/linux/flatpak/smoke-test.sh
flatpak run net.ezrabibleapp.electron
```

For ARM64, substitute `aarch64` in the bundle filename.

The smoke test checks Electron, SWORD and SQLite inside the installed sandbox.
From the desktop, also check that a SWORD module can be downloaded and opened
and that a note survives closing and reopening the app.

For publishing a verified listing, see the [Flathub maintainer checklist](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/build_scripts/linux/flatpak/FLATHUB.md).
