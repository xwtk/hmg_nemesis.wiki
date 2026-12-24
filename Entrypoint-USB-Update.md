# Entrypoint Variant 2: USB Update Package

> [!CAUTION]
> This reuses the stock USB system-update flow to run **unsigned code as root**. Use a correctly prepared USB drive and follow the steps exactly; a wrong image can brick the unit.

This is the second NEMESIS entrypoint. The first is covered in [DSP OTA Entrypoint](Entrypoint-DSP-OTA).

Unlike variant 1, it doesn't need Engineer Mode's DSP OTA menu. Instead it reuses the USB system-package upgrade flow that already ships on the unit. The build script is `USB package path/make_nemesis_installer.py`, and the Installer APK sources live in the same folder; the install itself is done by the NEMESIS binary (`nemesis usb-install`, `NEMESIS Source/native/install.c`).

Target:

- Head unit: Gen5W (HKMC), Telechips **TCC803x**
- OS: Android **4.4.2** (KitKat)
- Firmware family exercised in development: **260507**
- Entry in the car: standard USB system-package upgrade

---

## 1. Preparing the `new_system_package` File

The stock extractor reads a tar whose name is `new_system_package_{BRAND}.{REGION}.{VARIANT}.{VERSION}.tar`. The build script writes one file per (brand × region × variant) pair so a single stick covers the full matrix; the real-world matrix is listed in `BRANDS`/`REGIONS`/`VARIANTS` near the top of `make_nemesis_installer.py`. `VERSION` is a placeholder high enough that the unit accepts it as an upgrade.

> [!NOTE]
> From NEMESIS 1.18.0 this flow is slimmer. The tars stage only two files — the NEMESIS binary and the Installer app — and the full NEMESIS payload rides on the stick as an ordinary `type=update` zip, `NEMESIS-core.zip`. The Installer no longer shows an agreement screen; it is a status viewer, and the binary does the install. The older four-member, agreement-file flow is gone.

Each tar reuses the members of a genuine stock template (`--template path/to/new_system_package_*.tar`) verbatim, except for the single `./usb_news/../../../data/property/persist.sys.usb.config` entry, which is dropped. In its place the build script writes two new members whose names start with `./usb_news/../../.../` so the extractor, whose working directory is `/storage/upgrade/usb_news/`, writes them outside that directory:

| Tar member name                                                             | Lands at                                          |
|-----------------------------------------------------------------------------|---------------------------------------------------|
| `./usb_news/../../../data/local/tmp/nemesis/nemesis`                        | `/data/local/tmp/nemesis/nemesis` (the NEMESIS binary; init runs it as the swverify service) |
| `./usb_news/../../../data/app/NEMESIS-Installer.apk`                        | `/data/app/NEMESIS-Installer.apk` (Installer)     |

Nothing in the stock flow validates member names. The binary comes first and the Installer last, so an extraction cut short leaves no app, and therefore no boot poke.

The tars no longer carry a copy of NEMESIS. The real payload is a `type=update`, `id=nemesis.core` zip (`tools/make_update_zip.py`), written onto the stick as a plain file `NEMESIS-core.zip`. The binary reads it from the stick during the install.

Build:

```sh
cd "USB package path"
make TEMPLATE=/path/to/new_system_package_*.tar
```

The output goes to `USB package path/out/`. Copy it to the root of the USB stick, next to `NEMESIS-core.zip` and the extras the build already put there (`splash.png` and the RSA-signed `NEW_TarList.txt_encrypted*`).

## 2. Installing the APK and Files Into the System

Plug the stick into the head unit. The stock Upgrade UI lists the tars; accept the upgrade. For every tar on the stick the stock extractor runs `tar -x` with `cwd = /storage/upgrade/usb_news/`, which writes:

- The NEMESIS binary into `/data/local/tmp/nemesis/` (owned `shell:shell`, extractor-written as root).
- The Installer APK into `/data/app/`, where the Package Manager scans it at the next boot and installs it as `com.nemesis.installer`.

The unit reboots as part of the normal upgrade flow. On the next boot, PM registers the Installer, and its `BootReceiver` pokes the misc service straight away — there is no agreement screen and no Proceed/Decline. Nothing has touched `/system` yet.

## 3. Starting the NEMESIS Installation

The Installer's `BootReceiver` calls:

```
service call com.hkmc.misc 6 s16 <10-char>
```

Transaction `6` of `com.hkmc.misc` reads an `int` equal to the `s16` argument's **length** and calls `setSystem(int)` with it. A 10-character argument therefore selects `setSystem(10)`, whose effect is to set `persist.sys.swverify=nemesis`. `init.daudio.rc`'s matching line

```
on property:persist.sys.swverify=nemesis
    start nemesis_sw
```

starts a oneshot root service whose `exec` is `/data/local/tmp/nemesis/nemesis` — the staged NEMESIS binary. With no arguments and `argv[0]` under `/data/local/tmp/nemesis`, it runs as `nemesis usb-install`, `uid=0`.

`usb-install` drives a status screen in the Installer (`/storage/upgrade/NEMESIS-status`, which the app polls) instead of asking anything:

1. Moves the stock `new_system_package_*.tar` and their list on the stick into `NEMESIS-used/`, so the stock SW-upgrade scan stops re-applying them (each re-apply would rewrite the Installer APK and kill the status app).
2. Waits for the stick to mount and `NEMESIS-core.zip` to appear (bounded), copies it to `/data`, and installs it through the shared `nemesis update` path (verify `MD5SUMS`, ELF-and-run check, backup, atomic apply, quickboot hook, root CAs). It installs on a fresh unit or over an older NEMESIS, leaves a newer one alone, and nothing on `/system` changes until every file is ready.
3. Clears the `swverify` trigger (the 11-char misc arg), puts `persist.sys.QB.use.allow` back as the Installer noted it, removes the Installer and the staged binary, and reboots.

If no package is found, the trigger is cleared so the flow doesn't re-fire every boot; after two empty tries in a row the Installer removes itself. A real failure (bad verify, remount, apply) leaves the unit as it was and keeps the trigger, so re-inserting the stick and restarting retries. To use the stick on another car, move the files in `NEMESIS-used/` back to the top of the stick.

After a successful install, `/data/local/tmp/nemesis/` is empty, `swverify` is cleared, and the unit boots with NEMESIS in exactly the state a variant-1 install leaves. The uninstall procedure is shared; see [Install Internals](Install-Internals).
