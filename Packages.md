# NEMESIS Packages

> [!NOTE]
> This page assumes NEMESIS is already on the unit.

NEMESIS is the head unit’s **Debugging Execution Interface**. A **package** is a zip you install through it. Its tools, daemons and optional APKs live under `/data/nemesis/apps/<id>/`, where they can be started, launched or removed without reflashing the system image.

To install a zip from USB, use `NEMESIS.data` with `type=install` ([Run Scripts](Run-Scripts) explains execute vs install). To open Manager, use `type=open` ([Debugging Execution Interface](Debugging-Execution-Interface)).

---

## 1. What a Package Is

A zip with **`NEMESIS.data`** (INI) at its **root**. The builder copies the whole directory tree into the zip, with paths relative to the package folder.

Installed layout:

```text
/data/nemesis/apps/<id>/          unpacked tree
/data/nemesis/packages.db         id|name|locked|types|package-version|short-desc
/data/nemesis/services.db         registered services
```

The service manager seeds the locked core packages **`usb-handler`** and **`nemesis.update-monitor`**. Only a NEMESIS wipe, or a `nemesis update` package carrying newer copies, can remove or update them.

Installing an `id` that's already there is an **update** (Yes/No in Manager when Android is up). With Android down, a stick is only handled if it has `NEMESIS.emergency`, and then without a prompt. There's never a second copy of the same id.

---

## 2. `NEMESIS.data` — `[nemesis]`

| Key | Required | Meaning |
|-----|----------|---------|
| `version` | recommended | Descriptor format: `1.3`, `1.2`, `1.1` or `1.0`. Missing means `1.0`. Dotted numbers only. `1.3` is needed for a LivePatch fingerprint pack (see [LivePatch §3.5](LivePatch#35-the-dex-engine)). A newer version than this release reads (for example `1.4`) makes the package incompatible: the Store says to update NEMESIS, and install refuses it even with the risk accepted. NEMESIS update packages are exempt. |
| `favicon` | no | `1.2`: an image inside the package (PNG or JPEG, up to 256 KiB), shown in the Store, My Packages and on the package's page. It must be a relative path with no `..`. Missing, too large, or not an image shows the generic app icon. |
| `id` | yes | Install id. Max 64 characters: letters, digits, `.`, `_`, `-`. No leading `.` or `-`, no `..`. |
| `name` | recommended | Display name (defaults to `id`) |
| `type` | recommended | Comma list, e.g. `application,service` (shown in `pkg-list`). A `1.0` descriptor names this key `types`, and each format reads the other name as a fallback. |
| `package-version` | recommended | The package's own version. Dotted numbers only; anything else is refused. Used for updates and for `depends`. |
| `short-desc` | recommended | One line for lists. Over 64 characters is refused. |
| `detailed-desc` | no | Text for the details screen. Over 256 characters is refused. |
| `changelog` | no | One line on what this version changed, shown as "What's new" under the update in the Store and on the details screens. Over 64 characters is refused. Older NEMESIS ignores it, so it needs no `version` bump. |
| `depends` | no | Comma list of `id` or `id@spec`, and `!id` or `!id@spec` for packages this one cannot live with. See below. |
| `os` | no | Comma list of OS version globs, or `any`. Missing means `any`. Over 1024 characters is refused. |
| `models` | no | Comma list of model globs, or `any`. Missing means `any`. Over 1024 characters is refused. |
| `preinstall` | no | Script run **before** the tree is copied, cwd = staging dir |
| `postinstall` | no | Script run **after** copy, APK install, and service register; cwd = `/data/nemesis/apps/<id>` |
| `preuninstall` | no | Script run after services are stopped, before APKs/`rm` |
| `postuninstall` | no | Copied to tmp then run so it still exists after the tree is deleted |
| `livepatch-first` | no | `1`: this package's `[file.N]` outputs go under every other package's LivePatch steps. For tools that manage files themselves. See [LivePatch](LivePatch#38-tools-that-manage-files-themselves-livepatch-first). |

A package may also carry `[patch.N]`, `[file.N]` and `[prop.N]` sections to change stock files and properties without writing `/system`. See [LivePatch](LivePatch).

From NEMESIS 1.18.0, `[setting.N]` sections give a package settings on its page in Manager. See [Settings](#7-settings--settingn).

All of these scripts run as **root**. Services can use `system` with `uid=system`, but hooks always run as root.

Hook, `[app.N]` and `[service.N]` paths may be absolute, but any path containing `..` is refused at install.

A `spec` in `depends` is one of:

| Spec | Installed version must be |
|------|---------------------------|
| `any`, or no `@spec` | Anything |
| `1.2` | Exactly 1.2 (`1.2.0` counts as the same) |
| `>=1.2` | 1.2 or newer |
| `<=1.2` | 1.2 or older |
| `1.2-1.5` | From 1.2 to 1.5 |

A `!` turns the item into an incompatibility: `depends="base@>=1.0,!other,!legacy@<=2.0"`. The package won't install while `other`, or `legacy` 2.0 or older, is installed, and neither can those while it is; the user has to uninstall one first. A package can't name itself, or both need and refuse the same id.

`os` and `models` items may use `*` and `?`. `nemesis compat <zip|package-id>` prints the verdict and its reasons:

| Verdict | When |
|---------|------|
| `full` | `os` matches |
| `partial` | `os` does not match, and `models` matches |
| `incompatible` | Neither `os` nor `models` matches |

`incompatible` stops the install with exit code 20 until you pass `--accept-risk`. Manager asks first.

The verdict only covers the head unit. Dependencies show up as reasons but don't change it; they're checked at install:

| Exit code | When | Output lines |
|-----------|------|--------------|
| 21 | The update no longer satisfies an installed package that depends on this one | `dependent <id>\|<name>` |
| 22 | A dependency is missing or the wrong version. `--accept-risk` does not override this. | `dep-missing <id>`, `dep-version ...` |
| 23 | This package and an installed one exclude each other with `!` | `conflict <id>\|<name>` |

Uninstalling a package that others depend on exits 4 and lists them. You can update a dependency while its dependents stay installed, as long as the new version still satisfies them. `install --force` doesn't skip these checks; it only carries on when the old version's uninstall hook or `pm` fails during an update.

When a package needs something, Manager looks on the USB drive first, then online. If it finds everything, it lists what it will install or update (dependencies first) and asks before going ahead. If something is missing, the install stops and says what.

---

## 3. Applications — `[app.N]`

Any number of sections: `[app.0]`, `[app.1]`, …

| Key | Meaning |
|-----|---------|
| `kind` | `sh` — launchable script. `apk` — file passed to `pm install -r` |
| `path` | Relative path of that script or apk inside the package (`bin/tool.sh`, `app/Something.apk`) |
| `package` | Android package name. Uninstall calls `pm uninstall` with this name |
| `component` | Activity `package/class`. `pkg-launch` prefers this |
| `uid` | `root` (default) or `system` |

`nemesis pkg-launch <id>` walks `[app.N]` in order. A `component` starts that activity. Otherwise a `package` starts its launcher activity. Otherwise `kind=sh` runs the script. A `kind=instance` service for that package is started too.

`kind=apk`: install runs `pm install -r` on the file at `path`. KitKat `pm` prints `Success` or `Failure [...]` and still exits 0, so NEMESIS trusts that text. While `sys.boot_completed` is `1`, this head unit rejects a signer that is not on the OEM allowlist and `pm` prints `INSTALL_PARSE_FAILED_INCONSISTENT_CERTIFICATES`, including for a package that was never installed. NEMESIS sets `sys.boot_completed` to `0` for that `pm` call only, then restores the previous value. It does not rebroadcast `BOOT_COMPLETED`. If that failure is `INCONSISTENT_CERTIFICATES` and `pm path` shows the package is already present, NEMESIS uninstalls it and retries once. Uninstall calls `pm uninstall` with `package`, or with the package half of `component`. With neither key, uninstall does not call `pm`. When Android is up, a `pm` result other than `Success` fails the NEMESIS install. When Android is down, the apk stays in the package tree and `pkg-launch` tries `pm install` then.

---

## 4. Services — `[service.N]`

Sections `[service.0]`, `[service.1]`, … The registry name is **`<package-id>/<name>`**, so two packages can both use `name=daemon`.

| Key | Meaning |
|-----|---------|
| `name` | Local name (required) |
| `kind` | `sh` (default) — `/system/bin/sh` on `path`. `instance` — `am start` / `am startservice` on `path` (needs Android). |
| `path` | Script relative to the package, or activity/service component for `instance` |
| `uid` | `root` (default) or `system` (uid/gid 1000) |
| `mode` | `restart` — svcmgr restarts when the pid dies. Ordinary packages stop after 5 rapid deaths; the locked `usb-handler` is always restarted. `background` — start once, no restart. `once` — wait for exit. |

`kind=instance` waits while Android is down. `kind=sh` doesn't need zygote.

A `mode=restart` service that dies 5 times is disabled, and `service list` shows it as `failed`. Starting it by hand gives it one more run; if it stays up for 10 seconds, the count resets and restarts work again. If it dies during that run, it stays disabled. Installing, updating or uninstalling the package also resets the count.

`sh` services log stdout and stderr to `/data/nemesis/logs/<id>/<name>.log`, which survives reboots.

CLI:

```sh
nemesis service list
nemesis service start hello.tool/hello-daemon
nemesis service stop hello.tool/hello-daemon
nemesis service status hello.tool/hello-daemon
nemesis log service hello.tool/hello-daemon
```

`service stop` lasts until `service start`, a reinstall, or the next time the service manager starts (a reboot). Built-in services always restart.

---

## 5. How to Create a Package

### 5.1 Directory

```text
my-tool/
  NEMESIS.data
  bin/tool.sh          # optional app
  svc/daemon.sh        # optional service
  scripts/pre.sh
  scripts/post.sh
  scripts/preun.sh
  scripts/postun.sh
  app/Something.apk    # optional
```

Minimal `NEMESIS.data`:

```ini
[nemesis]
version=1.1
id=my.tool
name=My Tool
type=application,service
package-version=1.0
short-desc="One line for the list"
os=any
models=any
preinstall=scripts/pre.sh
postinstall=scripts/post.sh
preuninstall=scripts/preun.sh
postuninstall=scripts/postun.sh

[app.0]
kind=sh
path=bin/tool.sh
uid=root

[service.0]
name=my-daemon
kind=sh
path=svc/daemon.sh
uid=root
mode=restart
```

Scripts must be `#!/system/bin/sh` and use toolbox only. To change `/system`, use `nemesis remount rw` and `nemesis remount ro`. Toolbox `mount -o remount,rw /system` returns `Operation not permitted` on this unit even as uid 0 (the kernel refuses a remount that would drop `nosuid`). Hooks and `nemesis root` put `/data/nemesis/bin` first on `PATH`, so a bare `mount -o remount,rw /system` in a hook is wrapped. You can still `export PATH=/sbin:/vendor/bin:/system/sbin:/system/bin:/system/xbin` for other tools.

Before installing or updating from a USB drive or the Package Store, NEMESIS Manager asks the user to confirm a package that may get past LivePatch: with descriptor `version` 1.2 or earlier, a script line with `remount rw`; from 1.3, a `remount` line with `--bypass-livepatch`. Comment lines, `.md`, `.txt`, `.html` and `.data` files, and binaries are not read. `nemesis pkg-info <zip>` shows the result as `syswrite=1`. `nemesis install` on the command line does not ask, and neither does an update from a stick while Android is down.

Worked examples in the source tree: `examples/package-hello/`, `examples/package-hello-v2/` (`mode=background` on v2), and `packages/usb-handler/`. `adb.tcp` and `wireless.projection` now have their own repositories, [xwtk/adb.tcp](https://github.com/xwtk/adb.tcp) and [xwtk/wireless.projection](https://github.com/xwtk/wireless.projection).

Packages that change files or properties already on the head unit (`adb.tcp`, `wireless.projection`, `voicehandler.vr-gates`, `carplay.session`, `enhanced.projection`) do it with LivePatch: `[patch.N]`, `[file.N]` and `[prop.N]` sections in `NEMESIS.data`. `/system` is not written, and no hook backs up or restores live files. See [LivePatch](LivePatch). Their 1.x releases edited `/system` in place and kept a copy in `/data/nemesis/backup/<id>/`. The 2.x `preinstall` refuses to install while that backup exists, so uninstall the 1.x copy first. `carplay.session` is built for firmware 260507. `projection.tbt` is deprecated and removed; `enhanced.projection` covers it.

`enhanced.projection` 3.x is split into packages that stack (EPP 4 is only the control app):

- `projection.carplay-aa` (Wireless CarPlay and Improved Android Auto) is the base.
- `projection.turn-by-turn` (Turn-by-Turn Navigation Projection) needs the base.
- `projection.wifi-recovery` (Phone Projection after Wi-Fi Use) needs only the base.
- `projection.ev-routing` (EV Routing) and `projection.carplay-ultra` (CarPlay Ultra, experimental, only confirmed on the Ioniq 6) are add-ons on the base.

Each one ports on the output of the one below it. None of them installs next to `enhanced.projection` 3.x, so uninstall that first. The full set, with each package's repository, is on [Phone Projection](Phone-Projection).

### 5.2 Zip

```bash
python3 tools/make_nemesis_package.py /path/to/my-tool -o my.tool.zip
```

That zips every file under the directory. To inspect it on the unit, run `nemesis pkg-info my.tool.zip`.

### 5.3 Install on the Unit

**USB (the usual way):**

```ini
[nemesis]
version=1.0
type=install
path=packages/my.tool.zip
```

USB root:

```text
NEMESIS.data
packages/my.tool.zip
```

`path` must be relative, with no leading `/`, no `..` and no shell metacharacters. Plug in the stick and, if Android is up, confirm the install (or the update, if the id already exists). With Android down, the stick waits for Android unless its root also has `NEMESIS.emergency`.

**USB package list:** `type=list` opens the Package Store on the stick's own list. Each row is a section:

```ini
[nemesis]
version=1.1
type=list

[package.0]
path=packages/my.tool.zip
name=My Tool
short-desc=One line for the list
published=2026-10-31
```

`path` is required and follows the same rules; a row with a bad `path` is dropped. `name` falls back to `path`. Use `YYYY-MM-DD` for `published`, since date sorting compares the text.

**CLI:**

```sh
nemesis install /storage/usb0/packages/my.tool.zip
nemesis install --update /storage/usb0/packages/my.tool.zip
```

**Manager:** **Package Store** installs from the portal or a USB stick (a `type=list` stick, or a `type=install` stick, which shows its one package). Anything installed by any path appears in **My Packages**, which has Launch and Uninstall on the package's screen.

**Queue:** Store installs, USB installs and Manager uninstalls all go through one queue in `/data/nemesis/queue`, one job at a time. There's no progress popup; the job shows as a row in the Store and My Packages, under sections for available updates, in progress, needs attention and installed. Its rows show the script's status line and a progress bar that follows the time the job takes, with the current step named under it. The Store downloads up to 3 packages at once, and each download has an X to cancel it. A zip on a USB stick is copied to storage first, so pulling the stick out won't break the install.

```sh
nemesis queue add [--accept-risk] [--move] <zip>   # prints "queued <seq> <id>"
nemesis queue uninstall <id>
nemesis queue resume <seq|all> [--accept-risk]
nemesis queue delete <seq|all>
nemesis queue list
```

A hook calling `reboot` during a job doesn't reboot straight away. The reboot waits until the queue is empty, then NEMESIS shows a 15 s countdown with **Restart Now**, or **Later** to skip it. Outside a job, `reboot` and `nemesis reboot` act immediately. Jobs cut off by a reboot or power loss are marked **Interrupted**, and on the next boot Manager asks whether to continue them. A job that stopped inside a script is flagged, since the unit may be half-changed.

### 5.4 Uninstall

```sh
nemesis uninstall my.tool
```

Uninstall runs `preuninstall` in `/data/nemesis/apps/<id>/`, removes that package's APKs and services, runs `postuninstall` if the package lists one, then deletes the package directory. A LivePatch package's mounts and props are removed as part of the same queue job (see [LivePatch](LivePatch)).

Locked packages print `package is locked` and stay put; only Wipe NEMESIS removes them. If `preuninstall` or `pm uninstall` fails, the package stays, its services restart, and the exit code is 5. `--force` carries on past that failure.

---

## 6. Install Order (What the CLI Does)

1. Read `NEMESIS.data` from the zip, the copy nearest the root if there are several; reject a bad `id` or a `..` path.
2. Refuse if locked and already installed.
3. Require `--update` (or USB update confirm) if the id exists.
4. Refuse an update that would break an installed dependent (exit 21).
5. Refuse unmet dependencies (exit 22) and packages excluded with `!` (exit 23).
6. Refuse an `incompatible` package unless `--accept-risk` is passed (exit 20).
7. Extract to `/data/local/tmp/nemesis/stage/<id>` (zip-slip `..` members are not applied).
8. `preinstall` → LivePatch space check and porting (exit 25 / 26) → copy the tree to `/data/nemesis/apps/<id>/` → `pm install` APKs → LivePatch commit → register services → write `packages.db` → `postinstall` → start services. So a `preinstall` that refuses shows its own message before LivePatch reads any target.
9. An update first removes the old version (its `preuninstall`, `pm uninstall`, `postuninstall`), then runs step 8. Its LivePatch entries keep their place in each chain. If the new version then fails, the old version's patches are taken off too, so nothing stays mounted for a package that is gone.

Uninstall runs `preuninstall` → LivePatch re-ports the other packages' chains → `pm uninstall` → `postuninstall` → files removed.

Logs: `nemesis log dump` and `/data/nemesis/nemesis.log`.

---

## 7. Settings — `[setting.N]`

> [!NOTE]
> Settings need NEMESIS 1.18.0. An older version ignores these sections, and `nemesis setting` fails there. If the package cannot work without them, say so in its description.

A package lists its settings in `NEMESIS.data`. Manager shows them on the package's page, NEMESIS checks and keeps the values, and the package is told when one changes. The package needs no app of its own.

```ini
[setting.0]
key=units
type=choice
title=Distance units
choices=car:Same as the car|km:Kilometers|mi:Miles
```

```sh
units=$(nemesis setting get my.package units)
```

This section is an overview. The full reference, with every limit, error text and complete examples, is on [Package Settings](Package-Settings) (the same text ships as `examples/package-settings/README.md` in the source tree, next to a package that has one setting of every type and can be copied from).

### 7.1 A Setting

N is 0 to 255 and gives the order; gaps are fine.

| Key | Meaning |
|-----|---------|
| `key` | Name the package uses: up to 32 letters, digits, `_` and `-`, not starting with `-` |
| `type` | One of the types below |
| `title` | Name on screen, up to 64 characters |
| `summary` | A line about it, up to 256 characters |
| `default` | Value until the owner changes it |
| `page` | Key of a `type=page` setting: this one shows on that page |
| `show-if` | Shows only while another setting has one of these values: `mode=auto\|manual`. With `!=`, only while it has none of them |
| `applies` | When a change counts: `now` (default), `connect` (the next phone connection), `service` (the package's running services are restarted), `restart` (after the head unit restarts) |

| `type` | On screen | Value |
|--------|-----------|-------|
| `checkbox` | A checkbox | `1` or `0` |
| `choice` | One to choose from `choices=word:Name\|word:Name` | The word |
| `multi` | Several to tick from `choices=` | The words, with commas between |
| `slider` | A slider from `min=` to `max=`, with `step=` and `unit=` | A number |
| `number` | A number to enter; the same keys, all optional | A number |
| `text` | A line to enter, with optional `min=`, `max=`, `pattern=`, `hint=` and `secret=1` | Text, may be empty |
| `color` | One to choose from `choices=#rrggbb:Name` | `#rrggbb` |
| `app` | One of the installed apps | Its Android package name, or empty |
| `info` | Text that the package sets | Text |
| `hidden` | Nothing | A value of the package's own |
| `button` | A button that runs the script `run=`, after the question `confirm=` if there is one | None |
| `heading` | A heading over the settings that follow | None |
| `page` | Opens a page with the settings that name it in `page=` | None |

A package with a mistake in its settings is refused at install. `tools/make_nemesis_package.py` finds most mistakes on the PC.

### 7.2 Hearing of a Change

Use whichever suits the package:

- **A service** follows them with `nemesis setting watch <id>`, which prints `key=value` for every setting, then again for each one that changes.
- **A script**, `changed=` in `[settings]`, runs as root with the key as `$1` and the value as `$2`. It has 10 seconds. If it doesn't exit with 0, the first line it printed is shown under the setting.
- **An app** gets the broadcast `com.nemesis.action.SETTING_CHANGED` at the `receiver=` in `[settings]`. It should also read the values when it starts, since a missed broadcast is not repeated.

`read=` in `[settings]` is for a package that also keeps its settings in a file of its own: the script prints them as `key=value` lines when the settings are opened in Manager.

### 7.3 Commands

```sh
nemesis setting list my.package
nemesis setting get my.package units
nemesis setting set my.package units km voice 0
nemesis setting set --quiet my.package status "Connected"
nemesis setting reset my.package units
nemesis setting run my.package clear
nemesis setting watch my.package
```

`set` saves all of the values, or none if one does not fit. `--quiet` saves without telling the package. `set` and `reset` exit with 2 when the value was saved but the package could not apply it.

### 7.4 The Values

They are in `/data/nemesis/settings/<id>`, one `key=value` per line. Read the file if you like, but write only with `nemesis setting set`, and don't run it with `.` or `eval`.

- An update keeps what the owner changed, as long as it still fits. An uninstall deletes the file.
- A package can only change its own settings. This prevents mistakes; it is not a security boundary, since package scripts run as root.
- Any app can read the file, and `secret=1` only hides a value on screen. Don't keep a password there that must stay secret.
