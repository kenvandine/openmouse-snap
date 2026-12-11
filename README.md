# openmouse-desktop snap

Strictly confined snap of [OpenMouse Desktop](https://github.com/OpenMouse-Project/Desktop)
(the native GPUI app; the `openmouse` repository is the browser control panel).

- Base: `core26`, platform `amd64`
- Built from the `v1.7.0` tag with the `rust` plugin; the `gpu` extension provides Mesa/Vulkan
- Status: **not yet built or tested** (written without a snapcraft/LXD environment)

```bash
snapcraft pack
sudo snap install --dangerous ./openmouse-desktop_*.snap
sudo snap connect openmouse-desktop:hidraw-access
sudo snap connect openmouse-desktop:game-libraries   # optional: per-game profiles
```

## Device access

`/dev/hidraw*` is not covered by `raw-usb`, and the `hidraw` interface only takes slots from
gadget snaps. The snap declares a `system-files` plug (`hidraw-access`) for the device nodes and
for the sysfs/udev data libudev reads. It is super-privileged, so it needs a manual connect (or
store approval for auto-connect). `raw-usb` is left out on purpose, since it would add a device
cgroup that hides hidraw nodes.

Node permissions are still decided by udev. If the app shows "Mouse access is blocked", install
the upstream rule from the host (the in-app "Fix permissions" button can't work from a snap):

```bash
curl -fsSL https://raw.githubusercontent.com/OpenMouse-Project/Desktop/main/install-linux.sh | bash -s -- --help
```

## Known differences from the upstream build

- Single-instance socket renamed at build time to `snap.openmouse-desktop.*` (AppArmor requirement).
- Launch-on-login writes into the snap's own home, so it has no effect. In-app updates can't
  replace the read-only snap; the Store handles updates.
- Discord Rich Presence is unavailable (its socket is outside the sandbox).
- Game detection reads Steam, Heroic, Legendary and Bottles data only after `game-libraries` is
  connected; Flatpak-sandboxed launchers are not scanned.
