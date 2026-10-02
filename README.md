# Operator

Operator is a pragmatic, high-stability Linux® based operating system.

Operator comes with a desktop (Operator D) and server variant (Operator S). It
is designed to be infinitely hackable while retaining all security and stability
guarantees.

The server variant is an image-based container host: podman (with docker-CLI
compat) for applications, a firewall on by default, SSH, and the same
atomic-update and first-boot machinery as the desktop. See `docs/server.md`.

Like systems such as MacOS or Android, there is a meaningful difference between
system software and application software due to the system being distributed as
an image, rather than as individual packages.

To install software, users can go through one of three main methods:
1. Installing it via Flatpak (preferred)
2. Installing it within a `systemd-nspawn` container
3. Extending the system directly using `systemd-sysext`

Desktop profiles ship **GNOME Web (Epiphany)** as the default browser. It is
baked into the signed system image as an offline flatpak bundle and activated
into `/var/lib/flatpak` on first boot (no network needed), so it is present
from the first login. It remains a normal, removable system Flatpak
(`flatpak uninstall org.gnome.Epiphany`) that updates via `flatpak update`.

## Principles

1. Forgiving. If a competent administrator accidentally bricks their Operator
   installation, it's the system's fault.
2. Same everywhere. Every Operator machine on the same release runs the same set
   of core packages and system software.
3. Low maintenance. A well-configured (or default) Operator machine should
   require little intervention to continue running.
4. Freedom. Operator is Free Software, and as such, an operator may use it as
   they please.

## Repository

This repository hosts the mkosi configurations for Operator.

## Building

The Operator image is built using [mkosi](https://github.com/systemd/mkosi).
The distribution and release are fixed in `mkosi.conf` (`Distribution=fedora`,
`Release=44`).

The following command builds the final bootable disk image:

```sh
scripts/build
```

The generated image is at
`mkosi.output/Operator_<version>_<arch>.raw`.

### Booting

```sh
scripts/vm          # serial console
scripts/vnc         # VNC with virtio GPU
scripts/ssh         # SSH into the running VM via vsock (mkosi ssh)
```

The build is configured in `mkosi.conf`. Profile-specific configs are in
`mkosi.profiles/`.

### Local overrides

Local overrides go in `mkosi.local.conf` (not tracked by git). Start from
[`mkosi.local.conf.example`](mkosi.local.conf.example):

```sh
cp mkosi.local.conf.example mkosi.local.conf
```

### Secure Boot

Operator images are pre-signed for UEFI Secure Boot with the Operator signing
key. PK/KEK/db `.auth` enrollment files are placed on the ESP under
`\loader\keys\auto` at build time (via mkosi's `SecureBootAutoEnroll=`), so
when your firmware is in **setup mode**, systemd-boot enrolls them
automatically on first boot. If your firmware is not in setup mode, enroll the
certificate manually (`mokutil --import`, or your firmware's key-management
UI).

### COSMIC desktop

> **Experimental.** COSMIC is not yet fully supported. It builds and boots,
> but the supported desktop is **GNOME** for now — expect rough edges, missing
> features and bugs here, and know that new desktop work lands on the GNOME
> profile first.

To build with the COSMIC desktop, enable the `desktop` and `cosmic` profiles
in `mkosi.local.conf` and add the `cosmic-epoch` repository (see
[`mkosi.local.conf.example`](mkosi.local.conf.example)).

All desktop-family profiles (desktop, cosmic, gnome, shell) create
**systemd-homed** users with per-user LUKS-encrypted homes on a dedicated
home partition; the server profile uses classic passwd users and runs
podman for containers (see `docs/server.md`). First boot
runs the terminal `operator-firstboot` wizard (base desktop/server, and
shell) or a graphical wizard (cosmic, gnome). See `docs/install-flow.md`
for the full first-boot flow.

If you get stuck at "authenticating...", see `docs/known-issues.md`.

### GNOME desktop

> GNOME is Operator's fully-supported desktop. The COSMIC profile builds but is
> experimental — see the COSMIC section above.

To build with the GNOME desktop, enable the `desktop` and `gnome` profiles
in `mkosi.local.conf` (see
[`mkosi.local.conf.example`](mkosi.local.conf.example)).

GDM runs the login screen, and on a machine with no accounts it boots into
Operator's own GTK4/libadwaita first-setup wizard (via GDM's initial-setup
session), which creates a systemd-homed user. The same
systemd credentials as the other profiles provision it unattended. See
`docs/gnome.md`.

### Hyprland shell

> **Experimental, unsupported, not covered by CI.** This profile exists to
> run a bare Wayland compositor session; the supported desktop is still
> GNOME. See `docs/shell.md`.

The `shell` profile (enable `desktop,shell`) replaces the desktop
environment with greetd + tuigreet and a Hyprland session. Hyprland is not
packaged by Fedora 43/44, so it is pulled from a third-party COPR at build
time — read `docs/shell.md` before building.

See `docs/` for more: [architecture](docs/architecture.md),
[branding & services](docs/branding-and-services.md), [auth](docs/auth.md),
[first-boot](docs/install-flow.md), [server](docs/server.md),
[live installer](docs/live-install.md),
[boot counting](docs/boot-counting.md),
[OTA updates](docs/ota-updates.md), [update server](docs/update-server.md),
[testing](docs/testing-strategy.md),
[GNOME](docs/gnome.md), [Hyprland shell](docs/shell.md),
[release pinning](docs/rawhide.md), [CI/CD](docs/ci.md).

## Dependencies

- [mkosi](https://github.com/systemd/mkosi) — current main branch
- Python ≥ 3.13 (via `uv`)

### Python dependencies

Install with `uv sync`.

## Scripts

| Command | Description |
|---------|-------------|
| `scripts/build` | Build the image (`uv run mkosi -B -f`) |
| `scripts/build-live` | Build the production image + the live installer image (`Operator-Live`) |
| `scripts/build-vtoy` | Build the production image + the Ventoy vDisk live image (`Operator-Vtoy`); experimental, does not boot under Ventoy yet (see `docs/live-install.md`) |
| `scripts/install-test` | Boot the live image in a two-disk VM (vda=live, vdb=target) to test `operator-install` |
| `scripts/setup-ci-runner` | Provision a Fedora host as the self-hosted CI runner (build deps + /dev/kvm access + optional runner registration; see `docs/ci.md`) |
| `scripts/distclean` | Clean everything (`uv run mkosi -f clean && rm -rf mkosi.cache/`) |
| `scripts/vm` | Boot via serial console |
| `scripts/vnc` | Boot with VNC on `:0` (`-vga virtio`) |
| `scripts/ssh` | SSH into the running VM via vsock (mkosi ssh) |
| `scripts/update` | Update installed system via `mkosi sysupdate` (host-side) |
| `scripts/serve-updates` | Serve update artifacts over HTTP for dev OTA |
| `scripts/publish-updates` | Publish a signed update set to any S3-compatible store (provider-agnostic; see `docs/update-server.md`) |
| `scripts/publish-prerelease` | Stage unsigned artifacts in the prerelease store for local signing |
| `scripts/release` | Fetch a staged build, sign it locally, publish to the release store |
| `scripts/minio` | Run a throwaway local MinIO (S3-compatible) server for testing publishes |
| `scripts/sign-updates` | Sign the update manifest (SHA256SUMS + .gpg) |
| `scripts/gen-update-key` | Create/stage the dev update-signing key |

## License

This project is based on [ParticleOS](https://github.com/systemd/particleos),
which is originally licensed under the GNU Lesser General Public License 2.1.
The Operator Project invokes LGPL§3 to relicense the Library under the terms of
the GNU General Public License 3.0 in order to ensure the work is as copylefted
as possible under law.

**The ISO images, configurations and all other code works under the Operator
project are licensed under the [GNU General Public License 3.0](./LICENSE-V3).**
This means that you have a non-revocable, non-exclusive right to use the system,
read and modify the code, share copies and share your modified copies.

To the extent possible under law, [the copyrights and related or neighboring
rights to the documentation and art assets are fully waived](https://creativecommons.org/publicdomain/zero/1.0/).

Software used inside Operator which is not a part of the Operator Project are
licensed under their own licenses.

