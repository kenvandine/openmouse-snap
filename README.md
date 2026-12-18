# openmouse-desktop snap

Strictly confined snap of [OpenMouse Desktop](https://github.com/OpenMouse-Project/Desktop)
(the native GPUI app; the `openmouse` repository is the browser control panel).

- Base: `core26`, platform `amd64`
- Built from the `v1.10.1` tag with the `rust` plugin; the `gpu` extension provides Mesa/Vulkan
- Status: **not yet built or tested** (written without a snapcraft/LXD environment)

```bash
snapcraft pack
sudo snap install --dangerous ./openmouse-desktop_*.snap
sudo snap connect openmouse-desktop:hidraw-access openmouse-desktop:hidraw-device
sudo snap connect openmouse-desktop:hidraw-sysfs
sudo snap connect openmouse-desktop:game-libraries   # optional: per-game profiles
```

## Device access

`/dev/hidraw*` is not covered by `raw-usb`, and the `hidraw` interface only takes slots from
gadget snaps. Because the snap uses `opengl`, snapd confines it with a device cgroup, so the
nodes must be both allowed by AppArmor and tagged for the snap (without the tag, opening a node
fails with "Operation not permitted" even when udev permissions are right). The snap therefore:

- provides a `custom-device` slot for `/dev/hidraw*` and connects its own plug to it
  (`hidraw-access`), and
- reads what libudev needs through a `system-files` plug (`hidraw-sysfs`).

Both are super-privileged, so they need a manual connect (or Store approval for auto-connect).
`raw-usb` is left out on purpose.

Node permissions are still decided by udev. If the app shows "Mouse access is blocked", install
the upstream rule from the host (the in-app "Fix permissions" button can't work from a snap):

```bash
curl -fsSL https://raw.githubusercontent.com/OpenMouse-Project/Desktop/main/install-linux.sh | bash -s -- --help
```

## Fork patches

The build applies the `device-support` branch of
[kenvandine/OpenMouseDesktop](https://github.com/kenvandine/OpenMouseDesktop) on top of the upstream
tag: the branch's diff since it diverged from upstream (without `package.json`/lockfile), then any
`patches/*.patch` files for `@openmouse/*` after `npm ci`. Currently that adds Marathon M705 support
(a Logitech mouse with a fixed sensor and no DPI feature). If upstream changes the code a patch
touches, the build fails instead of shipping an unpatched app.

## Known differences from the upstream build

- Single-instance socket renamed at build time to `snap.openmouse-desktop.*` (AppArmor requirement).
- Launch-on-login writes into the snap's own home, so it has no effect. In-app updates can't
  replace the read-only snap; the Store handles updates.
- Discord Rich Presence is unavailable (its socket is outside the sandbox).
- Game detection reads Steam, Heroic, Legendary and Bottles data only after `game-libraries` is
  connected; Flatpak-sandboxed launchers are not scanned.
