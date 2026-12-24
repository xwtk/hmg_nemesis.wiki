# NEMESIS as a Debugging Execution Interface

> [!NOTE]
> This page assumes NEMESIS is **already installed**, and it runs commands with **root rights**. To install NEMESIS, see [Installation](NEMESIS-Documentation#installation).

NEMESIS is a **Debugging Execution Interface** for a Gen5W head unit. Once it's on the unit, it **installs packages** and **runs commands with root rights** for engineering, diagnostics and in-house development. How it got onto the unit isn't covered here; that's in [Install Internals](Install-Internals).

You can open the NEMESIS Manager app from USB or from a shell.

---

## 1. What It's Made Of

| Piece | Path / Identity | Role |
|-------|-----------------|------|
| CLI | `/system/xbin/nemesis` | Command entry for packages, services, logs, wipe, and a root shell |
| Manager | `/system/app/NEMESIS.apk` (`com.nemesis.manager/.MainActivity`) | My Packages, Package Store, Android Apps, Settings, services, logs |
| Watchdog | `nemesis watchdog` | Started at cold boot and QuickBoot; keeps the rest of the stack up |
| Service manager | `nemesis svcmgr` | Starts and restarts registered package services |
| USB Handler | Locked package `usb-handler` | Watches the USB mount and reads **`NEMESIS.data`** |
| Update Monitor | Locked package `nemesis.update-monitor` | Asks Manager every hour whether the 24 hour update check is due |
| Privileged channel | `/dev/nemesis.sock` and `/data/nemesis/root.sock` | Lets the Manager (and any other UID) run CLI operations with root rights while `/system` is `nosuid` |

On-disk data:

| Path | Survives Reboot? | Use |
|------|------------------|-----|
| `/data/nemesis/` | Yes | Packages, `packages.db`, `services.db`, socket, logs, pidfiles, USB session reply |
| `/data/nemesis/apps/*` | Yes | Unpacked package trees |
| `/data/local/tmp/nemesis/` | **No** (cleared on reboot) | Staging for zip extract / uninstall hooks only. Recreated when needed. |

Stock apps, the launcher and Engineering Mode are left unmodified.

---

## 2. How to Open It (Once It's on the Unit)

### 2.1 USB `type=open` (Normal)

Put just this file at the USB drive's root, as **`NEMESIS.data`**:

```ini
[nemesis]
type=open
id=open-manager
name=Open NEMESIS Manager
version=1
compat=gen5w
```

Plug in the stick and the USB Handler starts `com.nemesis.manager/.MainActivity`. There's an example in `examples/usb-stick-open/` in the NEMESIS source.

The Handler looks for `NEMESIS.data` on `/storage/usb0`, `usb1`, `usb2` and `/mnt/media_rw/usb*`. It ignores a stick with only `NEMESIS.sh` and **no** `NEMESIS.data`.

`type=open` needs Android running. If the framework isn't up, it's skipped.

### 2.2 Shell

When a shell is available:

```sh
am start -n com.nemesis.manager/.MainActivity
```

or:

```sh
/system/xbin/nemesis pkg-list
```

### 2.3 Faceplate or Steering Button

Press the button chosen in **Settings** three times to open Manager. If presses are more than 1.5 seconds apart, the count starts over. A repeat broadcast of the same press within 300 ms doesn't count, and neither does one from a different key family. The button still does its normal job too.

**Settings** offers **Setup** and **Navigation**. New installs use Navigation, and a saved Setup stays Setup. Any other saved value, including an older Custom choice, becomes Navigation.

---

## 3. Manager Screens

From 1.18.0 the Manager has a new look. Every section is one tap away in the left column, which scrolls when the sections don't all fit; the right column shows the section you picked. It follows the head unit's day and night modes and fits both 8-inch and 10.25-inch units. Messages appear in the page, where the button was pressed, and stay until they are read.

| Section | What's there |
|-----|--------|
| My Packages | The installed packages (locked core packages aren't listed). Packages that need attention come first, with the reason and what to do, and the section's name counts them. Tap a row for the package's page: its details, settings, Launch and Uninstall. |
| Store | Online and USB packages: available updates with **Update All**, **Featured**, **New**, **Recently updated** and the rest. Search, sort, compatibility colours, Install, Update, Uninstall. |
| Services | List, Start, Stop (`<package-id>/<local-name>`) |
| Storage | How full NEMESIS storage and Android's `/data` are, what each package takes up, and **Clear Cache**. Same report as `nemesis storage`. |
| Logs | The selected log (NEMESIS, logcat, or one service's); **Copy to USB** writes `/storage/usb0/NEMESIS-logs`; **Clear Log** empties it after asking |
| Settings | Trigger button, Auto-launch (which apps start with Android), Use built-in modem for network services, Reboot, Wipe NEMESIS |
| Advanced | ADB over USB and over Wi-Fi, the Wi-Fi picker, Engineering Menu and Dealership Menu |
| About | The installed version, Check for Updates, and codes to donate to the NEMESIS project |

Close is in the title bar. A package's page adds Launch and Uninstall, and a service's Start and Stop, to the bottom bar.

### 3.1 Package Store

Store colours:

| Colour | `compat=` | Meaning |
|--------|-----------|---------|
| Green | `full` | The OS version matches |
| Yellow | `partial` | The model matches, but the OS version does not |
| Red | `incompatible` | Neither OS nor model matches |

Yellow and red rows stay hidden until **Compatible only** is turned off. Installing a red row asks you to confirm first, on both tabs, then passes `--accept-risk`. A package's details page explains why it's yellow or red.

Dependencies don't affect the colour. They're checked at install time, and Manager offers to install anything missing that's on the USB drive or the portal. See [Packages](Packages).

The online tab is one page: available updates with **Update All** at the top, then **Featured** (the most downloaded packages), **New**, **Recently updated** and the rest, which can be sorted. A row shows the package's download count and a LivePatch tag when it uses LivePatch, a check mark with the installed version, and an update icon with the new version when there is one. Manager checks once a day, and again when the Store opens from a USB drive with a package list. You can cancel a download from its popup.

The online tab reads the catalog from xwtk.Portal. With slow or no internet the Store says what is wrong, keeps trying by itself and offers **Retry**; if a `type=list` stick is mounted, the Store switches to the USB tab. Downloads go to Manager's private cache, are checked against the portal's SHA-256, and are deleted after the install.

### 3.2 Checking for Updates

**About › Check for Updates** looks at a USB stick first, then the portal. If neither has an update, the popup says which one failed. About also shows the installed version, and an update that is downloaded and waiting.

The background check runs on the Update Monitor's hourly tick, but only goes out once 24 hours have passed since the last successful check. Until the clock is sane (the unit reads 2015 until it has real time), it uses the time since boot instead. A failed background check is silent and retried on the next tick. For what `nemesis update` does, see [Install Internals](Install-Internals).

### 3.3 Which Connection Manager Uses

All of Manager's traffic (Store, downloads, update checks) goes through one check. By default it allows Wi-Fi and USB or Bluetooth hotspots, and blocks the head unit's SIM connection; **Settings › Use built-in modem for network services** lifts that block. A blocked attempt shows the usual connection popup and logs the connection type and interface to `/data/nemesis/logs/manager/network.log`. The check looks at Android's connection type, then the default route's interface: `wlan*`, `bnep*`, `usb*` and `rndis*` pass, and anything else is blocked. This only covers Manager. A package's own network use is up to the package.

### 3.4 Recovery With Android Down

NEMESIS can recover Android when bad changes have broken it and services such as Zygote won't run.

With Android **up**, inserting a stick brings Yes/No dialogs for execute, install and update. With Android **down**, the Handler only acts if the stick's root also has a file named **`NEMESIS.emergency`**, and then execute, install and update run without a dialog. Without that file, the stick waits for Android and prompts as usual, so a stick left plugged in won't run again on the next boot. `type=open` and `type=list` always need Android.

---

## 4. CLI Reference

Everything goes through `/system/xbin/nemesis`. Manager calls them as the app user, and the watchdog’s command channel runs them with root rights.

```text
nemesis install [--update] [--core] [--force] [--accept-risk] <zip>
nemesis uninstall [--force] <package-id>
nemesis restore <package-id>
nemesis pkg-list
nemesis pkg-info <zip|package-id>
nemesis pkg-launch <package-id>
nemesis compat <zip|package-id>
nemesis compat-check <os> <models> [depends]
nemesis compat-batch (<os> <models> <depends>)... | -f <file>
nemesis blacklist [<package-id> <package-version> [name]]
nemesis setting list|get|set|reset|run|watch <package-id> ...
nemesis update [--force] [--accept-risk] [--no-reboot] <zip>
nemesis cacerts-install <dir>
nemesis usb-info [--list]
nemesis root [uid] [-c command]
nemesis remount [rw|ro] [--bypass-livepatch]
nemesis service start|status|stop|list <package-id>/<name>
nemesis log dump|logcat|dmesg|service <package-id>/<name>
nemesis ota-block on|off|status
nemesis selinux on|off|status|cmdline
nemesis prop get <key> | set <key> <value> | del <key>
nemesis livepatch status|safe on|off|repair <id> [--all]|discard <id>|stock <target> <dest>|selftest
nemesis health
nemesis storage [clear-cache]
nemesis adb usb-on|usb-off|tcp-on|tcp-off|status
nemesis wipe --confirm [--no-reboot]
nemesis version
nemesis watchdog | svcmgr | usb-handler | ping
```

Notes:

- `pkg-list` lines: `id|name|locked|types|package-version|short-desc|favicon|damaged` (`locked` and `damaged` are `1` or `0`). `name` and `short-desc` are percent-encoded for `%`, `|`, CR, and LF.
- `install` exit codes: 20 not marked compatible (pass `--accept-risk`), 21 the update would break an installed dependent, 22 a dependency is missing or the wrong version, 23 this package and an installed one exclude each other with `!`, 24 the package needs a newer NEMESIS (not a risk to accept), 27 the package version is on NEMESIS's blacklist (neither `--accept-risk` nor `--force` gets past it).
- `setting` manages a package's own settings (its `[setting.N]` sections). See [Packages](Packages#7-settings--settingn).
- `restore` reinstalls a damaged package offline, from the copy an update keeps. `storage` reports disk use and, with `clear-cache`, clears the Android system cache. `health` reports safe mode and stopped services. `adb`, `ota-block` and `selinux` back the Advanced and Settings toggles.
- `blacklist` with no arguments prints the package versions this NEMESIS refuses, one `id@spec` per line, in `depends=` syntax. 1.17.1 has `hmgapi@<=1.0.99.9` (HMG-API 1.1.0-rc.9 and older). With an id and a package-version it exits 1 and prints the refusal when that version is listed, else exits 0. The Manager asks before it downloads or queues a package or its dependencies, and shows the refusal in a popup. A USB stick package that is listed opens the same popup instead of the install question.
- `uninstall` exit codes: 4 other packages depend on it, 5 a hook or `pm uninstall` failed. `--force` carries on past 5, not past 4.
- `update` exit codes are in [Install Internals](Install-Internals).
- `usb-info` prints `mounted=`, `meta=`, `root=`, `type=`, `path=`. `usb-info --list` prints the stick's `NEMESIS.data`.
- `service list` lines: `qname|mode|state|pid`.
- `livepatch repair <id>` rebuilds a package's outputs; `--all` rebuilds all of them from stock, even for a package that lists its inputs with `input=`. `livepatch stock <target> <dest>` copies the stock file out from under any output. See [LivePatch](LivePatch).
- `nemesis root` with no `-c` is an interactive root shell. `nemesis root -c 'id'` runs one command. Any UID may use this channel.
- `nemesis remount rw` (or `ro`) remounts `/system` with `mount(2)` while keeping `nosuid`/`nodev`. Toolbox `mount -o remount,rw /system` returns `Operation not permitted` on this unit even as uid 0; do not use it. `nemesis root -c 'mount -o remount,rw /system'` is intercepted and uses the same path. Package hooks get `/data/nemesis/bin/mount` first on `PATH`.
- Folders where a LivePatch package adds a new file stay read-only after `remount rw`. `remount rw --bypass-livepatch` also takes those overlays down, so a script outside NEMESIS can write the real folders; the next `remount ro` (with or without the flag) puts them back, and so does the next boot. The files LivePatch serves are not visible while the overlays are down. Packages should use `[file.N]` instead, and a tool that manages files should hand them to LivePatch ([LivePatch](LivePatch), 3.8). Use the flag only when LivePatch can't do the job: a file written to `/system` directly is outside LivePatch, so safe mode can't boot stock past it, uninstall can't restore it, and conflicts with other packages aren't caught. Hooks of packages below descriptor `1.2` get the same effect from a plain `remount rw`, and the overlays come back when the hook ends ([LivePatch](LivePatch)).
- From `adb shell`, the unit's adbd leaves processes unable to mount even as root. `nemesis` notices this and runs the command through its root daemon instead, so installs, the install queue, LivePatch and `remount` work the same as from the Manager. A relative path to a zip is passed on as an absolute one. The command's output appears when it finishes.
- `watchdog`, `svcmgr` and `usb-handler` are the long-running pieces. They start at boot; you don't start them from Manager.
- `wipe` needs `--confirm`; on its own, `nemesis wipe` just prints usage. Wipe reboots the unit unless you pass `--no-reboot`.

PATH inside privileged commands:

```text
/data/nemesis/bin:/sbin:/vendor/bin:/system/sbin:/system/bin:/system/xbin
```

Stick to toolbox (`sh`, `cp`, `mv`, `rm`, `mount`, `logcat`, `am`, `dd`). Don't assume busybox or `awk`.

---

## 5. Boot Behaviour (Why It Is Still There After Reboot)

Cold boot: init `flash_recovery` runs `/system/etc/install-recovery.sh`, which starts `nemesis watchdog`. The shell waits until the watchdog has left that service’s process group and opened its command socket (`nemesis ping`), then returns so init does not kill the daemon with the oneshot.

QuickBoot: `on quickboot_fs` runs `qb_uid_check`, which executes `/system/etc/qb_runtime.sh`. The marked block at the end of that script starts the watchdog the same way.

The watchdog binds the command sockets, remounts `/system` read-write when it can, and polls for CLI requests. Pidfiles live under `/data/nemesis/` so they survive QuickBoot clearing `/data/local/tmp`. A pidfile is trusted only when that pid’s `/proc` start time still matches (older files: the command line must still be `nemesis watchdog`). A reused pid cannot block the next start, which is what left the USB Handler down after a reboot. The locked `usb-handler` service is restarted without a 5-strike limit. USB inserts are handled only while that service is running; `svcmgr` starts it, and the watchdog starts `svcmgr`.

---

## 6. Quick Usage

1. Insert a USB stick with `NEMESIS.data` at its root, set to `type=open`.
2. Manager opens. Use My Packages, Services and Logs as needed.
3. To add software, use a stick with `type=install` and a zip. See [Packages](Packages).
4. To run a one-off script, use `type=execute` and `NEMESIS.sh`. See [Run Scripts](Run-Scripts).
5. From a PC shell, try `nemesis pkg-list`, `nemesis root` or `nemesis log dump`.
