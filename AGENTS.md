# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## What this repo is

Docker images for a Terraria dedicated server, in two flavours: **vanilla** (the official server) and **tshock**
(TShock, a modded server running on .NET 9). Images are published to `ghcr.io/beardedio/terraria` and Docker Hub
`beardedio/terraria`. There is no application code and no test suite. The repo is templates plus four scripts:
a Vanilla release check and three generators.

## Generated vs. source files

`containers/` and `README.md` are **generated**. Edit the sources instead:

| Generated                                  | Source                                                        |
| ------------------------------------------ | ------------------------------------------------------------- |
| `containers/<flavour>/<version>/Dockerfile` | `template/<flavour>/Dockerfile.template`                      |
| `containers/<flavour>/<version>/run-*.sh`   | `template/<flavour>/run-*.sh` (copied verbatim)               |
| `containers/<flavour>/latest`               | first vanilla entry / newest TShock release                   |
| `README.md`                                 | `template/readme.template` + tag list built from `containers/` |

`bin/01-update-images` deletes every `containers/<flavour>/<version>/` folder and recreates it from the template,
so a hand edit in `containers/` is lost on the next run. Template placeholders: `%%VERSION%%`, `%%DOWNLOAD_URL%%`
(and `%%TAGS%%`, `%%YEAR%%` in the readme template).

## Commands

Run from anywhere; each script `cd`s to the repo root itself.

```bash
./bin/00-check-vanilla [--dry-run]     # add a new Vanilla release to template/vanilla-versions, trim to 5 Release lines
./bin/01-update-images [github_token]   # regenerate containers/ (calls the GitHub API for TShock releases)
./bin/02-update-readme                   # regenerate README.md from template + containers/
./bin/03-build-images                    # docker build every containers/*/*/Dockerfile
./bin/03-build-images push               # also push, plus <flavour>-latest and latest tags
```

`03-build-images` has no single-image option. To build or check one image:

```bash
cd containers/vanilla/1.4.5.8 && docker build --build-arg VCS_REF=$(git rev-parse --short HEAD) -t terraria-test .
docker run --rm -it -v /tmp/tconfig:/config terraria-test   # interactive: prompts to create/select a world
```

Images tag as `<flavour>-<server version>`. `CI_REGISTRY_IMAGE` sets the registry (default `ghcr.io/beardedio/terraria`).
`latest` points at the vanilla flavour (`LATEST_FOLDER="vanilla"` in `03-build-images`, `latest_folder` in
`02-update-readme`).

## How server versions get in

- **Vanilla:** listed in `template/vanilla-versions` (`<version> <download-url>` per line). `bin/00-check-vanilla`
  maintains it: it reads the current server file name from `https://terraria.org/api/get/dedicated-servers-names`
  (undocumented; see `docs/adr/0001-discover-vanilla-releases-from-terraria-org.md`), adds the new version, and keeps
  only the newest version of each of the 5 newest Release lines (e.g. `1.4.6.3` replaces `1.4.6.2`). It fails without
  changing anything when the file name isn't exactly 4 digits, the version is older than the one listed for its
  Release line, or the download isn't a zip. When it fails, add the line by hand (the next daily run trims the
  file). `01-update-images` builds every line, sorted by version number, newest first as `latest`. The image's
  `VANILLA_VERSION` label is the version with dots removed (e.g. `1458`).
- **TShock:** fetched automatically from the `Pryaxis/TShock` GitHub releases: up to 5 releases, stopping at `v5*`,
  skipping drafts, keeping at most one prerelease (and only if it is the newest), using the `linux-x64` asset.
- **tshock-dev:** disabled. Its code in `01-update-images` is commented out, `containers/tshock-dev/latest` is
  empty, and `template/tshock-dev/` is unused (old Mono/AppVeyor build).

## CI (`.github/workflows/main.yml`)

Runs on push to `main` that touches `containers/**` or `template/**`, weekly (Mon 09:00 UTC), or by manual
dispatch. It runs `01` then `02`, commits the result as `CI: Autobuild Repo` (author `bskrtich-ci`), then builds
and pushes every image to ghcr.io and Docker Hub, and updates the Docker Hub description. Every run rebuilds every
image, so base-image updates reach all tags weekly. Changes to `bin/` alone don't trigger a build.

`.github/workflows/check-vanilla.yml` runs `00-check-vanilla` daily (08:00 UTC) or by manual dispatch. If the
version list changed, it commits it as `bskrtich-ci` (e.g. `CI: Add Vanilla 1.4.6.3, drop 1.4.6.2`) and starts the
Auto Build workflow with `gh workflow run`, because a push made with `GITHUB_TOKEN` doesn't trigger workflows.

## Runtime contract of the images

Both flavours share it, and the README documents it for users:

- `/config` volume holds world files, `serverconfig.txt`, `banlist.txt` (vanilla) and logs (TShock). TShock also
  exposes `/tshock/ServerPlugins` as a volume.
- Env var `world=<file>.wld` starts that world from `/config`. The container exits if the file is missing. Without
  it, the server prompts interactively.
- Extra `docker run` args pass through to the server binary (`exec $CMD $@` in `run-*.sh`).
- The server needs a TTY (`-it` / `tty: true`), or it throws `NullReferenceException` loading a world.
- Both Dockerfiles write `/root/My Games/Terraria/favorites.json` to work around a server error.

## Style

`.editorconfig`: 4-space indent by default, 2 for YAML/JSON, LF line endings, final newline.

## Agent skills

### Issue tracker

Issues live in GitHub Issues for beardedio/terraria (via the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
