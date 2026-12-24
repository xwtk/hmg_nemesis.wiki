# NEMESIS Install Internals

> [!NOTE]
> To install NEMESIS on your car, follow [Installation](NEMESIS-Documentation#installation) instead. This page is for developers: how the installer writes NEMESIS onto `/system`, and how it comes off again.

> [!WARNING]
> This writes to the `/system` partition and changes how the unit boots. Only install builds that match your head unit, and have a way to recover before you start.

This page covers the on-disk install and removal. The firmware paths that first run the installer as root are the [DSP OTA Entrypoint](Entrypoint-DSP-OTA) and the [USB Update Entrypoint](Entrypoint-USB-Update). Day-to-day use after the install is in [Debugging Execution Interface](Debugging-Execution-Interface).

---

## 1. Build the Flash Tar (PC)

From the Linux NEMESIS tree (ext4; don't build on NTFS or WSL mounts):

```bash
cd "USB OTA troubleShooter path"
make
```

The Makefile builds the shared sources in `NEMESIS Source/` first (native CLI, Manager APK), then writes:

- **`out/ota_package_troubleshooter.tar`**, copied as **`out/ota_package.tar`** (identical bytes)

Then it runs `verify_tars.sh`. The host checks require a single tar member named `troubleShooter`, a SUID install (`chown root:root` **before** `chmod 4755`), the QuickBoot hook marker, a dalvik wipe **only in the OTA script**, no `persist.sys.swverify`, no busybox, and blobs copied with `dd` into a temp file and then `cp` onto `/system` (never `dd` onto a live ELF).

Copy **`ota_package.tar`** to the **root** of the USB stick; that's the name the DSP agent looks for. Each GitHub Release also has pre-built tars.

For the USB update package entrypoint (variant 2), use `USB package path/` instead. See [USB Update Entrypoint](Entrypoint-USB-Update).

---

## 2. Flash on the Car

1. Engineering Mode › USB Copy › **DSP** › **Update OTA**.
2. Confirm the extract: **UNTAR OK** or `OTA_PKG_EXTRACT true`, then `Success to execute,troubleShooter`.
3. **Error 684** afterward is expected, since there's no `ota_info`. **651** means the tar didn't extract.
4. The script shows **Welcome to NEMESIS.**, then **Installing...**, writes `/system`, `sync`s, and shows **NEMESIS installation completed successfully, restarting.** It then runs `/data/nemesis/ota-finish.sh`, which sleeps 5 seconds, deletes `/storage/upgrade/*`, `sync`s, and **reboots**. The delete happens after the script has handed off, so removing `/storage/upgrade` doesn't cut off the toast.

MAP_PREPARE `execl`s `/storage/upgrade/troubleShooter` as **uid 0 / gid system**, **before** RSA validation. See [DSP OTA Entrypoint](Entrypoint-DSP-OTA).

### Units NEMESIS 1.17 and Later Refuse

LivePatch replaces `/system/bin/app_process` with its own wrapper, so 1.17 and later won't install where another tool has already changed that file. Every route checks first and stops without changing anything: the troubleshooter, the USB package (the Installer app shows the reason before **Proceed**, and its root script checks again), and the core update (`scripts/migrate.sh` fails and the previous version is put back). The rules are in `boot/compat.sh`. The Installer app has a Java copy of them, and `tests/compat_test.sh` checks that both agree.

Wherever an app can show one, the reason appears in a popup the owner closes with OK, never a toast. The Installer app shows its own dialog. The core update writes the reason to `ui.error`, so the Manager's "update failed" popup (in-app or from a stick) shows it under its text. The troubleshooter and the Installer's root script open the NEMESIS Manager's dialog when NEMESIS is installed. On a unit without NEMESIS there's no app to show a popup, so those two fall back to the head unit's toast.

- **HMG-API older than 1.1.0-rc.10** (version from `/data/hmgapi/installed.txt`, or the `hmgapi.app` version in the app), or HMG-API of unknown version: *"NEMESIS 1.17 and later are not compatible with your HMG-API version, update it or uninstall to continue installation."*
- **The same, with NEMESIS 1.17 or later already on the unit** (LivePatch's wrapper in `app_process`, or the `app_process.real` it keeps): *"NEMESIS 1.17 and later are not compatible with your HMG-API version. Update HMG-API to 1.1.0-rc.10 or later to continue installation. Do not uninstall HMG-API before updating it: with NEMESIS 1.17 installed, uninstalling this HMG-API version will render the HU inoperable."*
- **No HMG-API, and `app_process` is not stock**: *"NEMESIS 1.17 and later utilize a critical system component (app_process binary) for additional features, which has been modified, restore it to factory state to continue installation."* When NEMESIS's own wrapper is in place, the check reads `app_process.real` instead. The unit keeps no list of its build's files, so "stock" means what every build's binary is: the dynamic AOSP `app_process` that starts `ZygoteInit` (it names `/system/bin/linker`, `com.android.internal.os.ZygoteInit` and `NO_ADDR_COMPAT_LAYOUT_FIXUP`). It must also name nothing a wrapper would: another `app_process.*`, `LD_PRELOAD`, `/data/`, HMG-API, Leafia or Xposed. A patch that changes the binary's code and adds none of these strings would pass.

### Overlay (NEMESIS Already Running)

The installer:

- sends TERM/KILL to the pid at the start of `/data/nemesis/watchdog.pid`, `svcmgr.pid`, and `pids/usb-handler+usb-handler` (and the old `/data/local/tmp/nemesis/` copies if present), only if that process is NEMESIS
- slices ELF and APK from `$0` with `dd` into `/data/nemesis/.extract.$$`
- **`rm -f` destination, then `cp -f`** onto `/system/xbin/nemesis` and `/system/app/NEMESIS.apk`

The watchdog and `svcmgr` restart each other, so they may come back mid-install. Until the final reboot they run from the old binary's deleted file. That's harmless, because the new files go in with `rm` then `cp`.

Truncating a running `/system/xbin/nemesis` in place (`dd of=` that path) returns **ETXTBSY** and leaves the old binary. That's why an earlier overlay could keep printing `not SUID root (euid=10208)`: the Manager was new, but the CLI wasn't.

Manager's Dalvik odex is deleted **only during this OTA script**, not on every boot.

---

## 3. What Is Written

| Path | Mode / Notes |
|------|----------------|
| `/system/xbin/nemesis` | `04755`, owner `root:root` |
| `/system/app/NEMESIS.apk` | `0644`. Manifest `MAIN` only (no `LAUNCHER`). |
| `/system/etc/install-recovery.sh` | `0755`. Stock firmware has no useful file here; init `flash_recovery` runs it at class `main` oneshot. |
| `/system/etc/qb_runtime.sh` | **Append** of a `NEMESIS_QB_HOOK` block if the marker is not already present. Stock body is not replaced. |
| `/system/etc/security/cacerts/<hash>.0` | `0644`. Added root CAs for HTTPS. A name that already exists is left alone. Added names are recorded in `/data/nemesis/owned-cacerts`. |
| `/data/nemesis/` | Created. Package database lives here. |
| `/data/nemesis/livepatch/engine/porter.jar`, `porter.out` | `0644`. LivePatch dex engine and its output version. Without it a LivePatch install stops with "LivePatch engine missing". |
| Dalvik | `rm` of `system@app@NEMESIS.apk@classes.dex` under `/data/dalvik-cache`, `/data/dalvik-cache/arm`, `/cache/dalvik-cache` **once at install**. |

**Not written / not patched:** `Launcher_WP3`, `package_lists.xml`, Engineering Mode, Settings, `boot.img`, MICOM, `persist.sys.swverify`.

`install-recovery.sh` only starts the watchdog (and refreshes `chown`/`chmod` on the CLI). It does **not** delete odex. The watchdog double-forks and calls `setsid()`, so the init oneshot can exit without killing the tree. The QuickBoot hook does the same if `/system/xbin/nemesis` exists.

After the reboot, `svcmgr` seeds the **locked** packages `usb-handler` and `nemesis.update-monitor`. The only ways to remove or update them are a wipe, or a `nemesis update` package carrying newer copies.

---

## 4. Verify After Reboot

```sh
ls -l /system/xbin/nemesis          # -rwsr-xr-x root root
ls /system/app/NEMESIS.apk
ls /system/etc/install-recovery.sh
grep NEMESIS_QB_HOOK /system/etc/qb_runtime.sh
/system/xbin/nemesis pkg-list       # includes usb-handler|...|1|
```

Open Manager with a USB `NEMESIS.data` set to `type=open`. My Packages, Services and Logs should load without `not SUID root`. Manager is optimized (dexopt) **once** after the install, not on every boot.

---

## 5. Uninstall (Wipe)

Wipe is the supported way to remove NEMESIS. It remounts `/system` with `nemesis remount rw` (`mount(2)`, keeping `nosuid`), not toolbox `mount -o remount,rw /system`.

### 5.1 From Manager

**Settings › Wipe NEMESIS** shows two dialogs. The first lists what will be removed; the second reminds you to reset any head unit options you changed by hand, such as USB mode. Answering Yes to both runs `nemesis wipe --confirm`.

### 5.2 From a Shell

```sh
/system/xbin/nemesis wipe --confirm
/system/xbin/nemesis wipe --confirm --no-reboot
```

Without `--confirm`, the CLI prints usage and does nothing. A successful wipe reboots the unit unless you pass `--no-reboot`.

### 5.3 What Wipe Removes

1. Every installed package tree, including locked core packages such as `usb-handler`, with uninstall hooks, in install order. If an uninstall fails, wipe stops there, prints `wipe blocked <id>|<name>`, and exits 3 with NEMESIS still installed. Fix that package and wipe again.
2. Root CAs listed in `/data/nemesis/owned-cacerts`. Certificates NEMESIS did not add are not touched.
3. Manager dalvik cache entries.
4. `/system/app/NEMESIS.apk`
5. `/system/etc/install-recovery.sh` (deleted entirely; stock had nothing required here)
6. The `NEMESIS_QB_HOOK` block stripped from `/system/etc/qb_runtime.sh` (stock lines kept). The two blank lines an OTA install adds around the block stay, as they did in 1.15.
7. `/system/xbin/nemesis`
8. `/data/nemesis` and `/data/local/tmp/nemesis`

If `/system` stays read-only, wipe prints **`wipe incomplete`** and returns 1; the CLI and APK may still be there.

Stock apps aren't restored or rewritten, because they were never patched.

### 5.4 `usb_bundle/uninstall_nemesis.sh`

If `/system/xbin/nemesis` exists, it runs `nemesis wipe --confirm` and reboots. If the CLI is already gone, it does its best: remounts, deletes the same `/system` files, strips the QuickBoot marker, and removes `/data/nemesis` and `/data/local/tmp/nemesis`. When the binary is still there, use the CLI wipe instead.

A factory **system image** flash also removes `/system/xbin/nemesis` and the APK.

---

## 6. Updating NEMESIS

An update replaces the core files without a DSP OTA. It can come from a stick (`type=update`), from **Settings › Check for updates**, or from a shell:

```sh
/system/xbin/nemesis update /storage/usb0/nemesis-update-1.18.0.zip
```

Each GitHub Release has a ready update bundle (`nemesis-update-<version>.zip`) with a minimal `NEMESIS.data` next to it. Copy both to the root of the drive. The `NEMESIS.data` is just:

```ini
[nemesis]
version=1.1
type=update
path=nemesis-1.18.0.zip
```

Build the zip on the PC from the `NEMESIS Source/` folder:

```bash
python3 tools/make_update_zip.py -o nemesis-update-1.18.0.zip --version 1.18.0 --no-qb-hook
```

`--no-qb-hook` leaves out `core/qb_hook.sh`. An update runs the binary already on the unit, and on real units 1.16 and 1.16.1 fail when rewriting the hook, so a zip meant for them must not include it.

The zip has `id=nemesis.core`, `type=update`, and a `package-version`. It holds `core/nemesis`, `core/porter.jar` and `core/porter.out` (the LivePatch dex engine), `scripts/migrate.sh` and `scripts/compat.sh`, optionally `core/NEMESIS.apk`, `core/install-recovery.sh`, `core/qb_hook.sh`, `core/cacerts/` and `core-packages/*.zip`, plus an `MD5SUMS` that must list every file.

The update runs the updater of the version already on the unit. Updaters before 1.17 do not know `core/porter.*`, so `scripts/migrate.sh` (from `boot/migrate.sh` unless `--migrate` names another script) places them in `/data/nemesis/livepatch/engine`. Before that it runs the check in `scripts/compat.sh` ([units 1.17+ refuses](#units-nemesis-117-and-later-refuse)) and exits non-zero on a refused unit, so the previous version is put back. A `--migrate` of your own must do both, or LivePatch packages with a dex patch fail with "LivePatch engine missing" on units updated from 1.16.x. The build stops when `out/porter.jar` is missing (`make porter`).

What it does:

1. Refuses a zip that isn't marked compatible, is older, or is the same version. `--accept-risk` and `--force` override these.
2. Checks every file against `MD5SUMS` and runs the new `core/nemesis` once. A binary that cannot run on this unit is refused with exit code 8.
3. Copies the current core files to `/data/nemesis/update/backup`.
4. Stops the daemons, remounts `/system`, places the new files, and adds any new root CAs.
5. Installs `core-packages/` and runs `scripts/migrate.sh`.
6. Reboots, unless `--no-reboot` is passed.

`/system/etc/qb_runtime.sh` is replaced with a rename once the new copy is synced, so a power cut leaves either the old file or the new one. If a step after the backup fails, the backup goes back in. The result is written to `/data/nemesis/update/last-result`.

| Exit code | Meaning |
|-----------|---------|
| 0 | Updated |
| 1 | Usage error or bad zip |
| 7 | Older than installed (pass `--force`) |
| 8 | `MD5SUMS` check failed or the new binary does not run, nothing changed |
| 9 | Already up to date |
| 10 | Failed, previous version restored |
| 11 | Failed, and the restore failed too |
| 20 | Not marked compatible (pass `--accept-risk`) |

---

## 7. Persistence Summary

```text
DSP OTA MAP_PREPARE
  -> /storage/upgrade/troubleShooter (uid 0)
  -> writes /system/... + install-recovery.sh + qb hook
  -> reboot (then 684 on the OTA UI)

Cold boot:  init flash_recovery -> install-recovery.sh -> nemesis watchdog (detach)
QuickBoot:  qb_runtime.sh NEMESIS_QB_HOOK -> nemesis watchdog
Watchdog -> svcmgr -> usb-handler + command sockets
```

To remove NEMESIS, wipe it or reflash a stock system. DSP OTA has no uninstall, short of flashing a `troubleShooter` that does the same deletes.
