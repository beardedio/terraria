# Terraria Server Images

Docker images that run a Terraria dedicated server, built for each supported server release and published for
anyone to pull.

## Language

### Flavours and versions

**Flavour**:
A kind of Terraria server the repo builds images for: Vanilla or TShock.
_Avoid_: variant, edition, server type

**Vanilla**:
The Flavour that runs the official dedicated server from the Terraria developers, unmodified.
_Avoid_: official, stock

**TShock**:
The Flavour that runs TShock, a community server modification with extra admin features and Plugin support.
_Avoid_: modded

**Server version**:
The release number of a Flavour's server software, as used in its Tag: a Terraria release for Vanilla
(`1.4.6.2`), a TShock release for TShock (`6.2.1`).
_Avoid_: version (unqualified), build

**Release line**:
The Vanilla Server versions that share their first three parts (`1.4.6` for `1.4.6.2`). Newer Server versions in a
Release line are bug-fix releases of it; only the newest one in each Release line gets an Image.
_Avoid_: minor version, series

**Terraria version**:
The game release a server is compatible with, which game clients must match to connect. For Vanilla it equals the
Server version; for TShock it is whatever that TShock release targets.
_Avoid_: game version, client version

### Publishing

**Image**:
A built Docker image for one Flavour at one Server version.
_Avoid_: build, container

**Tag**:
The name an Image is published under, `<flavour>-<server version>` (e.g. `vanilla-1.4.6.2`).
_Avoid_: version

**Latest tag**:
The `latest` Tag, which always points at the newest Vanilla Image, never TShock.
_Avoid_: default tag

**Flavour-latest tag**:
The `<flavour>-latest` Tag (e.g. `tshock-latest`), which points at the newest Image of that Flavour.

**Registry**:
A place the Images are published to under the same name: ghcr.io or Docker Hub.
_Avoid_: repo, hub

### Running a server

**Container**:
A running (or stopped) instance of an Image on a user's machine.
_Avoid_: image, server instance

**World**:
A saved Terraria world, as a `.wld` file, that a server loads and hosts.
_Avoid_: map, save

**Config volume**:
The user's directory mounted at `/config`. It holds their Worlds, server settings and, for TShock, logs.
_Avoid_: data folder, config folder

**Plugin**:
A TShock server extension loaded at startup. Only TShock has Plugins.
_Avoid_: mod
