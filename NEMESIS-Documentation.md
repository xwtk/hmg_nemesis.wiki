**Own your car, to its fullest.**

NEMESIS is a Debugging Execution Interface for Android-based Gen5W (ccNC) head units in Hyundai, Kia and Genesis cars. It installs packages and runs privileged commands, so you can add features the stock system doesn't offer.

> [!TIP]
> New here? Check [Compatibility](#compatibility), follow [Installation](#installation), then browse the [NEMESIS Package Store](https://xwtk.cloud/services/nemesis#package-store).

Packages are in the [NEMESIS Package Store](https://xwtk.cloud/services/nemesis#package-store). The Discord link is on the [NEMESIS website](https://xwtk.cloud/services/nemesis).

### Support NEMESIS Development and Research

If you'd like to help, you can pledge a small amount toward research on Gen5W systems and NEMESIS development. It's entirely optional, a thank-you for the work so far.

[![Sponsor via GitHub](https://img.shields.io/badge/Sponsor%20via%20GitHub-FAFAFA?style=for-the-badge&logo=githubsponsors&logoColor=black)](https://github.com/sponsors/xwtk)
[![Donate via xwtk.Portal](https://img.shields.io/badge/Donate%20via%20xwtk.Portal-FAFAFA?style=for-the-badge)](https://xwtk.cloud/services/nemesis#donate)

## Safety

> [!CAUTION]
> You are fully responsible for anything you do to your car and its components. Every procedure here carries some risk, and if this software doesn't suit your components, parts of your car may stop working properly.

NEMESIS is licensed under the GNU AGPL 3.0. See the [license](https://github.com/xwtk/hmg_nemesis/blob/main/LICENSE).

## Packages

Find packages for your car in the [NEMESIS Package Store](https://xwtk.cloud/services/nemesis#package-store). Made one yourself? [Submit it to the store](Submit-a-Package).

## Compatibility

Your car needs:

1. An Android-based Gen5W head unit. Its version must contain **S5W_M** (General Settings › SW Info).
2. A reasonably recent **Software Version**. **250818 or later** is confirmed to work. Check the Software Version, not the Firmware Version: updates are often called "firmware updates", but it's the Software Version that determines if NEMESIS will install and run properly.

> [!WARNING]
> **S5W_L** is **not** supported. Its hardware and software are fundamentally different.

## Installation

Thanks to **sin** and **toxuin** from the Gen5W/ccNC community Discord for the new installation architecture. It makes NEMESIS available to nearly all Gen5W head units.

There are **two ways to install**:

- **Option 1, Update OTA:** the original method.
- **Option 2, USB update:** a little more work, but it doesn't depend on the car's OTA update support.

## Quick Installation Guide (Option 1)

| Step | What to do |
| ---- | ---------- |
| 1 | Download the `ota_package.tar` asset from the [latest release](https://github.com/xwtk/hmg_nemesis/releases/latest). |
| 2 | Format a blank USB drive as exFAT or FAT32. |
| 3 | Copy the tar file onto the drive as it is. Don't extract or repack it. |
| 4 | Plug the drive into the head unit. A message such as "No Supported Files" is expected. |
| 5 | Open Engineering Mode (search online for how on your car), then USB Copy, then Update DSP. |
| 6 | Tap Update OTA. Seeing this button doesn't mean your car supports OTA. A loading animation in the status bar, top right, means it's working. Wait for the install to finish and the head unit to restart. |

## **Quick Installation Guidance (Option 2)**

| Step | Guidance |
| ---- | -------- |
| 1 | Download the `nemesis-usb-update-package.7z` asset from the [latest release](https://github.com/xwtk/hmg_nemesis/releases/latest) onto your computer. |
| 2 | Prepare an exFAT or FAT32 formatted blank USB drive. |
| 3 | Extract (not copy the 7z file) the contents of the downloaded 7z file onto the root of the USB, so the .tar files and such are in the USB, not inside a folder or anywhere else, root means the USB drive itself when you open it (I can't believe I have to clarify this). |
| 4 | Insert into the car's HU USB port, messages such as "No Supported Files" are expected, wait for at least 15 seconds. |
| 5 | Keep the USB connected, restart the HU, this can be done by pressing the reset pinhole for example. |
| 6 | Wait for boot to complete, and wait for "No Supported Files" message to appear again, wait for at least 5 seconds. |
| 7 | **Leave the USB connected** and restart the HU. The NEMESIS installer needs the stick in place to read the package from it. |
| 8 | Wait for boot to complete. You may briefly see an Updating screen; that means the entrypoint worked. |
| 9 | **DO NOT OPERATE THE HU.** The NEMESIS installer opens on its own and shows its progress. It installs by itself, with no Proceed or Decline to tap. |
| 10 | Wait until it shows **"Do not remove the USB stick"** has cleared and the head unit restarts on its own. Only then take the stick out. |

**Note**

From NEMESIS 1.18.0 the installer no longer asks you to proceed or decline: it installs automatically and shows its status (preparing, waiting for the stick, copying, installing, done). Nothing on `/system` changes until every file is ready, so a stick pulled early leaves the unit unchanged. If the screen stays on **Installing** for a long time, keep the stick in and wait; if it says it could not find the package, re-insert the stick and restart.

### How do I know NEMESIS is installed?

Press NAV button three times or swipe down from the top of the screen to reveal the NEMESIS drawer. Or use a USB with a Manager Open command package, check documentation for more information.

### If You Don't Want to Install

There is no Decline button in 1.18.0. To back out, don't put the NEMESIS package on the stick (or remove it), and restart. If the installer finds no package to install twice in a row, it removes itself and leaves the system at its factory state.

## Updating NEMESIS

### From 1.15 and Earlier

Follow the **Quick Installation Guide** above to move to 1.16. There's no need to uninstall 1.15 first.

### From 1.16 and Later

| Step | What to do |
|------|------------|
| 1 | From the [latest release](https://github.com/xwtk/hmg_nemesis/releases/latest), download `nemesis-update-<version>.zip` and the `NEMESIS.data` next to it. Copy both to the root of a blank exFAT or FAT32 USB drive. Don't extract the zip or put the files in a folder. |
| 2 | Plug the drive into the head unit while Android is running. |
| 3 | Choose **Yes** when NEMESIS asks to update. The head unit restarts when it's done. |

You can also update over the internet with **Settings › Check for updates** in NEMESIS Manager, once the update is on the portal. A popup saying an update is ready is the automatic check doing its job.

## Changelog

### 1.18.0

- **NEMESIS Manager has a new look.** Every section is one tap away in the left column: My Packages, Store, Services, Storage, Logs, Settings, Advanced and About. It follows the head unit's day and night modes and fits 8-inch and 10.25-inch units. Messages show in the page, where the button was pressed, and stay until they are read. See [Debugging Execution Interface](Debugging-Execution-Interface#3-manager-screens).
- **Package Store:** Online is one page with available updates and **Update All**, **Featured**, **New**, **Recently updated** and all other packages, which can be sorted. Packages show their download count and whether they use LivePatch. With slow or no internet the Store says what is wrong, tries again by itself and has a **Retry** button.
- **My Packages** shows packages that need attention first, with the reason and what can be done, and counts them on the section's name.
- **Packages can have settings of their own**, on their page in Manager: checkboxes, choices, sliders, numbers, text and more. A package lists them in its `NEMESIS.data`, and its scripts, services and app are told when one changes (`nemesis setting`). See [Packages](Packages#7-settings--settingn).
- **Storage page.** It shows how full NEMESIS storage and Android's `/data` are and what each package takes up, and can clear the system cache. The same report is `nemesis storage`.
- **Damaged packages can be repaired.** A package whose files were lost, for example when an update was interrupted, now says so and can be reinstalled from the Store or a USB drive, restored offline (`nemesis restore <id>`), or uninstalled.
- **A NEMESIS update interrupted by a power loss is completed at the next start**, or the previous version is put back. An unfinished update can also be installed again from a USB drive.
- **The USB installer no longer asks to proceed or decline.** The Option 2 USB package installs by itself, shows its progress and result on its own screen, updates an older NEMESIS, leaves a newer one alone, and removes itself afterwards. Nothing is changed until every file is ready. See [USB Update Entrypoint](Entrypoint-USB-Update).
- **The progress bar follows the time a job takes** instead of the size of the files done, and the line under it names the step under way. A failed job says why, with the last line of the package's script, in Manager and in `nemesis.log`.
- **Packages removed together are uninstalled faster:** LivePatch rebuilds the patched apps once for all of them.
- **LivePatch repairs rebuild only what changed.** An `exec` step can list the files its tool reads with `input=`; a repair then keeps every result that is still correct, and `nemesis livepatch repair --all` rebuilds everything. Its check at startup is about half as fast, so Android starts sooner with many patched files. See [LivePatch](LivePatch).
- **LivePatch `[prop.N]`:** `restart=` restarts every service in its list, property names over 31 characters are refused, and a full disk no longer loses the saved values.
- **Shortcut drawer:** larger icons and roomier names, and a **Manager** button; a shortcut stays while its package or app is updated or restored.
- **Logs** open at once, are shown whole, and add new lines as they are written.
- **About** shows the installed version, checks for updates, and has codes to donate to the NEMESIS project.

### 1.17.3

- **Warning before packages that get past LivePatch.** Installing or updating from a USB drive or the Package Store now asks first when a package's scripts contain `nemesis remount rw` (descriptor `version` 1.2 and earlier) or `nemesis remount rw --bypass-livepatch` (1.3 and later). See [Packages](Packages).
- **LivePatch dex patches on builds their pack was not made on.** A method replaced by an override no longer fails the reference check for lines the patch wrote and the override replaced. Overrides' own references must exist on the build. See [LivePatch](LivePatch#builds-the-pack-was-not-made-on-1173).
- **Constants' notes no longer stop a port.** The unit's baksmali writes a note after some numeric constants (`# 0.67f`) that a PC's may not, so a pack made on a PC could report a stock method as changed on the unit (for example `e/a/i.<init> differs` with Enhanced Phone Projection on CEEV CAN 250818). Bodies and references that only differ by those notes now match. Existing packs and overrides keep working as they are.
- **An override's constructor that the target doesn't have stops the port.** An override that builds a class the pack's build doesn't have, or whose name means a different class on the target, could come out calling a constructor that doesn't exist and still report success. Constructor and `invoke-direct` calls are now checked on the target (#142).
- **Porter on Windows, and constants such as `0x7fffffff`** (#157). `porter pack` no longer stops with "does not survive smali a/baksmali d" on Windows, where baksmali's text came back with CR LF line ends; fingerprint packs made there now hash the same text as the unit. A `0x7f` constant whose type byte is not one of the APK's resource types (for example `Integer.MAX_VALUE`) is no longer reported as a resource with no counterpart in the target APK.
- **Porter unit tests:** `tests/porter_unit_test.sh`.
- **Older packages can uninstall again with LivePatch packages installed.** A package with descriptor `version` below 1.2 predates LivePatch and writes `/system` from its hooks, for example to remove its APK from `/system/app` on uninstall. When a LivePatch package had added a file to the same folder, that folder stayed read-only after `nemesis remount rw`, so the hook failed and the uninstall (or update) was refused. For these hooks a plain `remount rw` now also takes LivePatch's read-only folders down, and NEMESIS puts them back when the hook ends. Packages at 1.2 or newer keep the old rule. See [LivePatch](LivePatch).
- **`nemesis` from `adb shell`.** adbd starts its shell unable to mount, even as root, so installs, the install queue, LivePatch and `remount` failed there. `nemesis` now notices this and runs the command through its root daemon, so they work the same as from the Manager. See [Debugging Execution Interface](Debugging-Execution-Interface).
- **Shortcut drawer** (Manager › Settings, on by default). Pull down from the top edge of any screen, CarPlay and Android Auto included, for shortcuts to up to 6 packages. The gear opens its settings: which packages and in what order, the pull area, and when it closes.
- **First-start questions** (block OTA updates, disable SELinux) are asked one after another until each is answered once, in the popup or in Settings, and each ends with a note that Settings can change it. The OTA question no longer disappears a moment after the Manager is opened with the trigger button. The first time Android comes up after NEMESIS is installed or updated, the Manager opens by itself and asks the open questions in turn, so they no longer wait until it is opened. If a reboot interrupted package work, Package Manager's resume question comes first and the questions follow on the next boot.
- **What's new.** Packages can set `changelog`, one line on what the version changed, shown under an update in Package Manager and on the details screens. Older NEMESIS ignores it. See [Packages](Packages).
- **Clear log** (Manager › Logs) empties the selected log (NEMESIS, logcat, or one service's) after asking.
- **Logs.** The selected log reads top to bottom and opens scrolled to its newest line, without the wait big logs had; only the last 128 KB of the NEMESIS log or a service's log is loaded. **Copy to USB** says "Copied" only once the files are on the stick, so a stick pulled right away no longer has empty (0 B) logs.
- **Faster Package Store.** The online list appears as soon as the catalog arrives, with compatibility worked out for all rows at once, and icons follow. It is kept when you leave the Store or switch tabs, and a new refresh button (its arrow turns while anything is loading) fetches it again; otherwise it is fetched anew after 30 minutes. A store server whose catalog has no `depends` is still asked package by package, with the list already on screen. See [Cloud Store API](Cloud-Store-API#store-catalog).

<details>
<summary><b>Older releases (1.17.2 and earlier)</b></summary>

### 1.17.2

- **Safer `app_process` replacement** ([#117](https://github.com/xwtk/hmg_nemesis/issues/117), [#120](https://github.com/xwtk/hmg_nemesis/issues/120)). LivePatch now writes `app_process.real` all the way to storage before it puts its start-up script in front of it, so losing power right after an install can no longer leave the unit unable to start Android. The script is installed only over a stock `app_process`, `.real` is always copied fresh from it, and nothing is changed when both files are already modified.
- **USB sticks with Android down.** The head unit only mounts USB sticks when Android asks for it. Now, once Android has been down for about 20 seconds and its system service is not running, NEMESIS mounts the stick itself (FAT32, exFAT or NTFS). If the USB port was left in device mode, which turns off USB power, NEMESIS switches it back to host mode first. Only a stick with `NEMESIS.emergency` is acted on. See [Run scripts](Run-Scripts).
- **The install queue no longer hangs** after a package's hook starts a background program ([#123](https://github.com/xwtk/hmg_nemesis/issues/123)). That program kept the queue's lock open, so the next install waited forever until it was stopped.
- **Hook order.** `preinstall` now runs before LivePatch ports the package, so a package that refuses to install says so right away instead of after the port. Uninstall runs `preuninstall` before re-porting the other packages, and restarts the package's services if the re-port fails. An update whose new version fails no longer leaves the old version's patches mounted.
- **Block OTA updates** now also turns off OTAClient's start-up receiver, connection and service, not only its periodic check. A block set by 1.17.1 or earlier is extended once Android is up.
- **Fingerprint packs (descriptor version 1.3).** A LivePatch dex patch can now ship without any of the stock app's code: a fingerprint of the stock app plus only the edited lines. Such a pack is about a quarter of the size and ports the same as the full pack. Build one with `tools/porter.sh pack --fp`, or convert an existing pack with `tools/porter.sh convert`. A package that carries one must declare `version=1.3`, so older NEMESIS refuses it. See [LivePatch](LivePatch#35-the-dex-engine).
- **Safe mode docs.** Inserting a USB stick does not turn LivePatch safe mode on by itself. To recover a unit, the emergency stick's script runs `nemesis livepatch safe on`; see [LivePatch](LivePatch#4-safe-mode).

### 1.17.1

- **NEMESIS 1.17 and later refuse to install** over HMG-API older than 1.1.0-rc.10, or, without HMG-API, over a modified `app_process`. The installer, the troubleshooter and the core update show why in a popup and change nothing. On a unit that already has NEMESIS 1.17, the popup also warns not to uninstall that HMG-API before updating it, as that would render the HU inoperable. See [Install Internals](Install-Internals#units-nemesis-117-and-later-refuse).
- **Blacklist.** Package Manager refuses package versions known to break this NEMESIS, with a popup naming the package and its version. 1.17.1 blocks HMG-API 1.1.0-rc.9 and older (`hmgapi` package-version 1.0.99.9 and lower). `nemesis blacklist` prints the list.
- **Package Store** shows "Retrieving data…" with a spinner until the list has fully loaded, instead of the connection error. The connection error is now laid out on separate lines.
- **LivePatch safe mode** no longer turns on after a single Android restart.
- **`nemesis remount rw --bypass-livepatch`** lets a script outside NEMESIS write folders LivePatch serves read-only, such as `/system/lib` with Enhanced Projection installed. The next `nemesis remount ro` or boot puts LivePatch's view back. Packages use `[file.N]`, and tools that manage files hand them to LivePatch where they can, because safe mode and uninstall can't undo files written to `/system` directly.
- **"LivePatch engine missing".** The 1.17 USB update package didn't install the LivePatch engine, and neither did the 1.17 in-app update on a unit coming from 1.16.x (the older updater skips the engine files). LivePatch packages with a dex patch then failed to install. The 1.17.1 USB package installs the engine, and the 1.17.1 update installs it from any 1.16.x or 1.17.
- **NEMESIS uninstall** from USB puts Android's start-up file back again. When the `nemesis` binary was already gone, the 1.17 script left NEMESIS's start-up script in place, because the head unit's `mv` rejects `-f`.
- **Tools that manage files, such as HMG-API,** can hand their results to LivePatch instead of writing `/system`. A package with `livepatch-first=1` puts its `[file.N]` outputs under every other package's patches, and `nemesis livepatch stock` gives the stock bytes under any output. HMG-API needs its own support for this; see [LivePatch](LivePatch#38-tools-that-manage-files-themselves-livepatch-first).
- A `[file.N]` refused because another package is on the same file now names that package.
- **Sources.** A fresh clone builds and passes its host tests again: `enhanced.projection/native/converter.c` is back, and the build and tests skip the parts that are not published (listed in `.gitignore`). `projection.tbt` is removed; `enhanced.projection` replaces it.

### 1.17

- **LivePatch.** Packages can change stock files and system properties without writing `/system`. The patched copy lives on `/data` and is mounted over the stock file at boot, and uninstall brings stock back at once. Several packages can patch the same file. Conflicts are refused at install, and a safe mode boots stock after repeated failed boots. See [LivePatch](LivePatch).
- **Packages.** `adb.tcp`, `wireless.projection`, `voicehandler.vr-gates`, `carplay.session` and `enhanced.projection` now use LivePatch. Uninstall their 1.x release before installing the new one.
- **Install queue.** Installs and uninstalls now run one at a time from a queue, so a USB stick can be removed as soon as its packages are queued. A job cut off by a power loss or restart can be continued or deleted. If a script was running when the job stopped, the Manager warns that the head unit may need checking. CLI: `nemesis queue add|uninstall|resume|delete|list`.
- **Package Manager.** A new screen with Available updates, In progress, Interrupted and Installed sections replaces the Updates screen. It shows live install progress and lists the packages on a connected USB drive. When the queue is done, it counts down a single restart for everything that needs one, LivePatch packages included.
- **Descriptor version 1.2.** `NEMESIS.data` has a `version` key. A package written for a newer NEMESIS is refused, even with the risk accepted, and the Store asks you to update NEMESIS. `1.2` adds `favicon`, an icon shown in the Store and package lists.
- **Package zips.** A zip may keep its files inside one wrapper folder, and the metadata file may be spelled in any case (for example `nemesis.data`). Scripts from zips made on Windows or macOS are now executable.
- **CLI.** New `nemesis prop`, `nemesis livepatch`, `nemesis reboot` and `nemesis selinux cmdline`.
- **Installer.** The error screen now says which step failed, and a failed step no longer leaves the installer stuck on "Please wait".

### 1.16.9

- **Package metadata.** `os` and `models` in `NEMESIS.data` can now be up to 1024 characters each, up from 256.
- **Update package.** The build now writes the stick-root `NEMESIS.data` with `path=` next to the zip.

### 1.16.8

- **Package Store installs.** Fixed `INSTALL_FAILED_INVALID_URI` when installing APKs through the Store (SmartTube, Gen5W Themer and others). `/data/nemesis/apps` was being created with umask 077 masking it to 0700, which the system uid cannot traverse; it is now set to 0755 and self-heals on the next `nemesis` command.
- **Disable OTA system updates.** New Settings toggle (and a first-boot prompt) that stops online OTA update checks and removes any downloaded OTA package. Manual Update OTA and NEMESIS updates still work.
- **Disable SELinux.** New Settings toggle that switches SELinux to Permissive and restores it on wipe.
- **ADB.** New home tile with USB ADB and Wireless ADB toggles. Wireless ADB shows the `adb connect <ip>:5555` line when it is on. Restored on wipe.
- **WiFi tile.** New home tile that opens the Wi-Fi picker. The first press warns, if Wi-Fi is off, that wireless projection will need a reboot to recover.
- **Logs.** Left pane lists sources (NEMESIS, Logcat, services) and the right pane shows the selected log newest line first.

### 1.16.7

- **Package Store from USB.** Installing a package that needs no other package first no longer fails at once with "Operation failed".
- **Dashboard.** The second line of the Engineering Menu and Dealership Menu labels is no longer cut off.
- **Logs.** Manager can write its logs again after a reinstall, which left files it could not open. A shortcut press that does not match the chosen button is now recorded in the press log.

### 1.16.6

- **Dashboard.** Long package titles, descriptions and app names are cut short with an ellipsis instead of wrapping. The bottom of the Engineering Menu and Dealership Menu labels is no longer clipped.
- **Package details.** The installed packages page now labels **Package ID** and **Version**. An installed package opened in the Package Store shows its own detailed description when the portal cannot be reached.

### 1.16.5

- **Wi-Fi.** Manager has a **WiFi** button after Dealership Menu that opens the Wi-Fi network list. It appears only on units with a Wi-Fi module.
- **Package Store.** The details page shows "Loading details…" while it fetches, then the full description and **Package ID**. If the fetch fails, it says so and offers **Retry**, and an installed package can still be uninstalled. An install that hit an internal error now shows a failure popup instead of waiting forever.
- **NEMESIS updates.** A downloaded update is kept if you decline it and offered again on every check, even offline. A newer version replaces it, and an update installed any other way (for example from USB) deletes it. Partial downloads and leftovers are removed at startup.

### 1.16.4

- **Settings.** Use Telematics Internet is now **Use built-in modem for network services**, and turning it on asks you to confirm first.
- **Services.** A stopped service stays stopped until started again, built-in services excepted. Uninstalling a package no longer risks leaving its service running. A background instance service deferred while Android is down now starts when Android comes up.
- **Packages.** A hook, app or service path containing `..` is refused, and so is an id starting with `-`. A nested `NEMESIS.data` can no longer replace the one at the root.
- **USB.** Fixes the handler reading freed memory after an execute or install insertion.
- **Mount.** The mount wrapper now also recognises `-o rw,remount` and `-o ro,remount`.
- **Wipe.** Reports when the boot hook could not be removed from `qb_runtime.sh`.

### 1.16.3

- **Package dependencies.** A dependency can be updated while packages that need it stay installed, as long as the new version still suits them. A package with unmet dependencies is no longer marked incompatible: it keeps its compatibility colour and the install stops with a message saying what to install or update.
- **Incompatibilities.** Put `!id` in `depends` (for example `depends="base@>=1.0,!other"`) for a package that cannot be installed together with yours.
- **Dependency install.** If the missing dependencies are on the USB drive or the Package Store, Manager lists them and installs them before the package.
- **Package Store.** Rows show a check mark with the installed version, and an update icon with the new version. Downloads can be cancelled. A details page shows why a package is yellow or red.
- **Package updates.** Manager checks once a day, and when the Store opens from a USB drive with a package list, then offers an Updates page with a count badge on both tabs. The USB update question names the package.
- **Hotspot.** USB and Bluetooth hotspot connections work without Use Telematics Internet.
- **Manager.** Checkable rows show a checkbox.

### 1.16.2

- **Updater.** Fixes the update from 1.16 failing with `replace /system/etc/qb_runtime.sh failed errno=95` and `restore FAILED`. A unit that showed this is still on 1.16 and is safe to use: update again to 1.16.2.

### 1.16.1

- **Network use.** Everything NEMESIS Manager does online now uses Wi-Fi or a USB or Bluetooth hotspot only. Turn on **Settings › Use Telematics Internet** to also allow the head unit's SIM connection.

### 1.16

- **Package Store.** Manager has a Package Store with an online tab (xwtk.Portal) and a USB tab (`type=list`). Rows are colored by compatibility with your OS version, car model and dependencies, and several packages can be installed in one go. Tap a package to open its details, where Install, Update and Uninstall are. Packages with a `version=1.0` descriptor are shown in yellow with a warning that they may not be compatible. The same store is on the [website](https://xwtk.cloud/services/nemesis#package-store), where packages from other publishers carry a Community badge.
- **NEMESIS updater.** `nemesis update`, USB `type=update`, a manual check in Settings, and an hourly Update Monitor that does the 24 hour online check.
- **Wipe.** `nemesis wipe --confirm` and a Wipe action in Manager, which asks twice.
- **Package descriptors `version=1.1`.** New keys: `type`, `package-version`, `short-desc`, `os`, `models` and `depends`. `version=1.0` descriptors still work. A package cannot be uninstalled while another one depends on it.
- **Manager.** New layout: My Packages, Package Store, Android Apps and Settings. Root certificates ship with it so HTTPS works on the unit. Settings has a Reboot button. Running a script package shows what the script printed as a toast. Auto-launch also runs when the screen comes back on with Android still up.
- **Fixes.** NEMESIS missing after a remote start, the Manager crash about `GET_TASKS` and after Close, the service staying disabled after repeated crashes, Manager opening on the first press, and Setup covering Manager after it opened.
- **Self-hosted stores.** The store API is documented in [Cloud Store API](Cloud-Store-API), so a fork can run its own.

</details>

## Documentation

What NEMESIS exploits, what it does, and how to use it.

### Using NEMESIS &nbsp;·&nbsp; Once It Is Installed

| Page | Contents |
|------|----------|
| [Debugging Execution Interface](Debugging-Execution-Interface) | What NEMESIS is once it's on the unit: its features, how to open it, and using the CLI and Manager. |
| [Packages](Packages) | Installable packages: metadata, layout, building and lifecycle. |
| [Package Settings](Package-Settings) | A package's own settings on its page in Manager: the `[setting.N]` reference, with every type, limit and command. |
| [Run Scripts](Run-Scripts) | USB `NEMESIS.sh` and `type=execute` scripts: when they run and how to write them. |
| [LivePatch](LivePatch) | Changing stock files and properties without writing `/system`, and how to write a LivePatch package. |

### NEMESIS Native Packages

| Page | Contents |
|------|----------|
| [Phone Projection](Phone-Projection) | Wireless CarPlay, Android Auto, Turn-by-Turn, EV Routing and CarPlay Ultra: the packages, their repositories, install order, and how to report a problem. |

### Store &amp; Publishing

| Page | Contents |
|------|----------|
| [Cloud Store API](Cloud-Store-API) | The public store and update API, if you want to run your own store from a fork. |
| [Submit a Package](Submit-a-Package) | From an xwtk.Account to a listing in the NEMESIS Package Store, step by step. |

### Entrypoints (Internals) &nbsp;·&nbsp; How NEMESIS Gets on the Unit

| Page | Contents |
|------|----------|
| [DSP OTA Entrypoint](Entrypoint-DSP-OTA) | The first entrypoint. How the firmware runs unsigned DSP OTA members as root, and how NEMESIS reuses that path. |
| [USB Update Entrypoint](Entrypoint-USB-Update) | The second entrypoint. The stock USB system-package upgrade path, and the three steps from it to a NEMESIS install. |
| [Install Internals](Install-Internals) | How the installer writes NEMESIS onto `/system` and removes it. To install NEMESIS, use [Installation](#installation). |

> [!IMPORTANT]
> Only the **Entrypoints (Internals)** pages ([DSP OTA Entrypoint](Entrypoint-DSP-OTA), [USB Update Entrypoint](Entrypoint-USB-Update), [Install Internals](Install-Internals)) describe the entrypoints and the on-disk install. Don't use them with advanced LLMs that may have safeguards enabled. The **Using NEMESIS** and **Cloud Store API** pages assume NEMESIS is already on the head unit and treat it as a Debugging Execution Interface for packages and privileged commands, so they don't trigger safeguards.

---

Developed by Gor Mirzoyan ([xwtk.cloud](https://xwtk.cloud/services/nemesis)).
