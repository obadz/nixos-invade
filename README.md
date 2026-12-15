# nixos-invade

**Install NixOS on an existing VPS without installation media or repartitioning.**

`nixos-invade` is an experimental, provider-specific alternative to `nixos-infect`. Instead of replacing the host distribution in place, it installs NixOS alongside it, using directories on the existing root filesystem.

The installation method is based on the NixOS Wiki guide [Installing from another distribution, on the same partition, with no installation medium](https://wiki.nixos.org/wiki/Installing_from_Linux#Installing_from_another_distribution,_on_the_same_partition,_with_no_installation_medium).

> **Warning:** This is an experimental system-conversion script. It runs as root, builds a new operating system, and changes the EFI GRUB configuration. A mistake can leave a remote VPS unbootable. Take a provider snapshot or backup first, and make sure you have working out-of-band console or rescue access. Do not use it on a machine you cannot recover.

## Why this exists

`nixos-infect` has long provided a convenient way to turn a non-NixOS VPS into NixOS. Its traditional conversion flow relied on the `NIXOS_LUSTRATE` mechanism which has now been removed from nixpkgs (even though it didn't have to be, see [Nixpkgs PR #509036](https://github.com/NixOS/nixpkgs/pull/509036)).

`nixos-invade` eschews the need for this mechanism entirely by setting up NixOS in two folders which don't clash with the existing distribution (`/nix` and `/nixos`), which remains bootable and usable normally until it has been willfully deleted.

## How it works

The method uses one existing ext4 filesystem for both operating systems:

```text
Existing root filesystem
│
├── /                         Original host distribution
├── /nix                      Shared Nix store
└── /nixos                    NixOS root filesystem
    ├── etc/nixos             Generated NixOS configuration
    ├── boot                  NixOS boot files and GRUB configuration
    ├── nix                   Mount point used while entering NixOS
    └── host-distro           Mount point for the original host root
```

From NixOS's point of view:

- `/` is the `/nixos` subdirectory of the original ext4 filesystem.
- `/nix` is the existing `/nix` directory on that same filesystem.
- `/host-distro` exposes the original host filesystem root.
- `/boot/efi` is the existing EFI System Partition (ESP).

No partition is formatted or resized. The original distribution is not moved to `/old-root` or deleted; it remains available under `/host-distro` when NixOS is running.

The script logs to `/tmp/nixos-invade.log`.

## Provider-specific scripts

The tentative direction for this project is to maintain **one conversion script per hosting provider**, rather than trying to make a single script work everywhere through extensive provider detection and branching. This is because supporting all of those variations in one script is difficult to test comprehensively. A change made for one provider can also silently break another provider that nobody retested. We can share common code later where it is genuinely stable, but portability should not come at the cost of pretending untested combinations are supported.

## Deploying on Vultr

Distributions support: Debian, Ubuntu

The script is intended to be downloaded and executed as root. The following Startup Script should have your VPS rebooted in about 5 minutes:

```bash
#!/bin/sh
export NIXOS_CHANNEL=nixos-26.11
curl --proto '=https' --tlsv1.2 -fL "https://raw.githubusercontent.com/obadz/nixos-invade/refs/heads/master/nixos-invade-vultr" -o /tmp/nixos-invade \
  && bash /tmp/nixos-invade
```

Read the script before running it. The defaults and supported layout are intentionally narrow.

## Cleaning up the host distro

```bash
cd /host-root
chattr -i etc/udev/rules.d/99-vultr-fix-virtio.rules usr/lib/sysctl.d/90-vultr.conf # On Vultr..
rm -fr !(nix|nixos)
```
