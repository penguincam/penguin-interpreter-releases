# Penguin Interpreter releases

The Penguin Interpreter is the software of a PenguinCam receiver. It logs in
to Reolink cameras on the local network. It serves each camera to UniFi
Protect and other ONVIF recorders as an ONVIF camera, with RTSP video and
motion events. It runs as a Podman container on a Debian, Ubuntu, Rocky or
Fedora host. This repository holds its published builds and the complete
source of each build. It holds no code.

## Status

Every release so far is a dev channel pre-release. Each was built by hand,
not by a workflow. No package, checksum list or tag is signed. The arm64
image archive on some releases is a cross build and has never run on a
Raspberry Pi. A signed package repository is planned and not built.

## What a release holds

| File | What it is |
| --- | --- |
| `penguin-interpreter_<version>_all.deb` | the package for Debian 13 and Ubuntu 25.04 |
| `penguin-interpreter-<version>-1.noarch.rpm` | the package for Rocky Linux and Fedora |
| `penguin-interpreter-kit-<version>.tar.gz` | the host kit: config, units and scripts |
| `penguin-interpreter-<version>-source.tar.gz` | the complete source of the build |
| `SHA256SUMS` | the sha256 of every file in the release |
| `penguin-interpreter-<version>-arm64-cross.docker.tar` | an arm64 image archive, on some releases only |

The `dev` release always holds the newest build, under file names that do
not change, such as `penguin-interpreter_dev_all.deb`. Each build also keeps
its own release, `dev-<yyyymmdd>-<commit>`, which is not changed after
upload. The release text names the container image the packages run, pinned
by digest.

## Install

On Debian 13 or Ubuntu 25.04, as root:

```sh
base=https://github.com/penguincam/penguin-interpreter-releases/releases/download/dev
curl -fLO "$base/penguin-interpreter_dev_all.deb"
curl -fLO "$base/SHA256SUMS"
sha256sum -c --ignore-missing SHA256SUMS
apt install ./penguin-interpreter_dev_all.deb
```

On Rocky Linux or Fedora, as root:

```sh
base=https://github.com/penguincam/penguin-interpreter-releases/releases/download/dev
curl -fLO "$base/penguin-interpreter-dev.noarch.rpm"
curl -fLO "$base/SHA256SUMS"
sha256sum -c --ignore-missing SHA256SUMS
dnf install ./penguin-interpreter-dev.noarch.rpm
```

To pin one build, put its release name in place of `dev` in the address,
for example `dev-20261214-ca034cd1d5f1`. Then use the file names that
release lists. `docs/INSTALL.md` in the source tarball shows how to add a
camera and start the services.

## Verify a download

**Checksum.** Download `SHA256SUMS` from the same release as the files. In
the folder that holds both, run `sha256sum -c --ignore-missing SHA256SUMS`.
Each downloaded file must print `OK`. Do not install a file that prints
`FAILED`.

**Signature.** No release carries a signature today. `SHA256SUMS` is not
signed, and the release tags are not signed. A matching checksum shows that
the file arrived whole. It does not show who built it. The only proof of
origin today is the HTTPS download from this repository on GitHub.

The first commit of this repository is not signed. Later commits are signed,
and `git log --show-signature` shows each signature.

## Source

Each release attaches the complete source of its build as the source
tarball. The tarball holds the code, the build files, the docs, the
vendored Rust crates and the neolink code the Interpreter links. The
Interpreter's source repository is not public yet, so the tarball is where
the source is published. `LICENSE` in the tarball holds the licence text.

## Build from source

Unpack the source tarball. `docs/BUILD.md` in it shows how to build the
container image with `scripts/build-image.sh`, on a Linux host with Docker
or Podman. `docs/DEVELOP.md` covers the Nix development shell and the
tests.

## Third-party code

The packages, the image and the source tarball hold third-party code under
its own licences. `SOURCE-MANIFEST.json` in the source tarball lists the
vendored crates. The arm64 image archive holds GStreamer plugins and other
programs, some under GPL-2.0-or-later. The `NOTICE` file in the image names
each component and its licence.

## Report a problem

Open an issue in this repository. Give the release name and the logs.

## Contributing

Changes to this repository come as pull requests from a fork into `main`.
Every commit is signed and carries a `Signed-off-by` line, as
`git commit -s` writes it. The sign-off certifies the
[Developer Certificate of Origin 1.1](https://developercertificate.org/),
unmodified.

## Security

Report a vulnerability as the organization's
[SECURITY.md](https://github.com/penguincam/.github/blob/main/SECURITY.md)
says. Do not put the details in a public issue.

## License

The Penguin Interpreter is licensed under `AGPL-3.0-or-later`. `LICENSE`
holds the full text of the GNU Affero General Public License, version 3. It
links `neolink_core`, also `AGPL-3.0-or-later`, so each package and image is
a combined work under the AGPL.
