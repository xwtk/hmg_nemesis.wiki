# NEMESIS Run Scripts (`NEMESIS.sh`)

> [!WARNING]
> Run scripts execute as **root** as soon as the USB drive goes in. Only run scripts you trust and understand.

NEMESIS is the head unit’s **Debugging Execution Interface**. A **run script** is a one-shot shell file on USB that runs with **root rights** and is **not** installed as a package. It suits a diagnostic command, a file copy or a short procedure. Anything that should keep running belongs in a [package](Packages).

This page assumes NEMESIS is already on the unit.

---

## 1. Two Different USB Files

| File | Role |
|------|------|
| **`NEMESIS.data`** | The INI descriptor. It's the **only** file the USB Handler reacts to. |
| **`NEMESIS.sh`** (or any relative path you name in `path=`) | The script. The Handler ignores it unless `type=execute` points at it. |

A stick with only `NEMESIS.sh` on it does **nothing** when inserted.

---

## 2. How the USB Handler Runs a Script

The Handler is the locked `usb-handler` service. In a loop, it:

1. Waits until a USB volume is mounted (`/storage/usb0`, `usb1`, `usb2`, or `/mnt/media_rw/usb*`).
2. Looks for **`NEMESIS.data`** on that volume.
3. Reads `[nemesis] type=` and `[nemesis] path=`.
4. Handles that descriptor once. It re-arms when the stick is unmounted, when `NEMESIS.data` disappears, or when the file’s identity (inode, size, mtime) changes. That way a new package on the same stick, or a reinsert after a stale mount, is picked up without restarting the service.

`type` values:

| `type` | `path` | Android up | Android down, with `NEMESIS.emergency` |
|--------|--------|------------|----------------|
| `execute` | required, relative | Yes/No, then run the script as root, cwd = USB root | **Runs without a dialog** (recovery) |
| `install` | required, relative zip | Yes/No, then `nemesis install` | **Installs without a dialog** |
| `update` | required, relative zip | Yes/No, then `nemesis update`. Same or older than the running core: a message, no prompt. | **Updates without a dialog** |
| `open` | optional | Starts Manager | Skipped (no UI) |
| `list` | not used | Opens the Package Store on the stick's list | Waits for Android |

Any other value: “Invalid package descriptor”.

**Android down.** The Handler only acts if the stick's root also has a file named `NEMESIS.emergency`; its contents don't matter. Without it, the stick waits for Android and then prompts as usual, so a stick left plugged in won't run again on the next boot. A recovery stick made for 1.15 needs this file added, or it does nothing on a unit whose Android won't start. `examples/usb-stick-recover-buildprop/` includes it.

With Android down, the head unit doesn't mount USB sticks on its own. Since 1.17.2, once Android has been down for about 20 seconds and its system service isn't running, NEMESIS mounts the stick at `/storage/usb0` itself (FAT32, exFAT or NTFS, like the head unit's own mounting). If the USB port was left in device mode, which cuts USB power, NEMESIS switches it back to host mode first, unless a PC is connected over USB. A stick without `NEMESIS.emergency` is unmounted again straight away. Leave the stick in for about a minute after the unit starts.

`path` is rejected as invalid if it:

- is empty for execute, install or update
- starts with `/`
- contains `..`
- contains any of `; | & \` $ ' " newlines ` ( ) < >`

If `type=` is still empty (an unfinished copy), the Handler waits up to about 3 seconds, then treats the descriptor as invalid.

A Yes/No dialog times out after **60 seconds**. Unplugging the stick cancels the wait.

---

## 3. The `type=execute` Descriptor

Example stick root (`examples/usb-stick-execute/`):

```text
NEMESIS.data
NEMESIS.sh
```

`NEMESIS.data`:

```ini
[nemesis]
version=1.0
type=execute
path=NEMESIS.sh
```

`path` can be any other relative name (`scripts/diag.sh`), as long as the file exists on the stick.

With Android up, a dialog asks whether to execute the compatible item on the USB drive. **Yes** runs the script and **No** skips it. With Android down and `NEMESIS.emergency` on the stick, the Handler logs `android down; auto-confirm` and runs it, so a stick can recover a unit that shows no UI. Without that file, the script waits for Android and then gets the dialog.

The script is started as:

```sh
/system/bin/sh <full-path-to-script>
```

with **cwd = USB root** and **uid root**. With Android up, exit code 0 shows a success dialog and anything else a failure dialog. The Handler waits until the script **exits**, or the USB drive is gone.

---

## 4. How to Write `NEMESIS.sh`

Use KitKat toolbox commands only:

```sh
#!/system/bin/sh
export PATH=/sbin:/vendor/bin:/system/sbin:/system/bin:/system/xbin
export LD_LIBRARY_PATH=/vendor/lib:/system/lib

# your commands
exit 0
```

Don't call `busybox`, `awk`, `inotifywait` or `unzip` unless you shipped them in a package. `nemesis` itself is at `/system/xbin/nemesis`, for `pkg-list`, `install`, `log dump` and the rest.

Keep the script on the USB drive, or copy what you need to `/data/nemesis/`. `/data/local/tmp` is cleared on reboot.

Minimal example (source `examples/execute-hello/NEMESIS.sh`):

```sh
#!/system/bin/sh
export PATH=/sbin:/vendor/bin:/system/sbin:/system/bin:/system/xbin
mkdir -p /data/nemesis
echo "execute-hello ok" > /data/nemesis/execute-hello.ok
exit 0
```

---

## 5. Making a Stick: Checklist

**Execute (automatic on insert):**

1. Format the stick so the head unit mounts it as usb0 (the usual layout for this unit).
2. Write `NEMESIS.data` with `type=execute` and `path=NEMESIS.sh`.
3. Put the script at that relative path. `chmod` isn't needed on VFAT.
4. To recover a unit whose Android won't come up, also add an empty file named `NEMESIS.emergency` at the stick's root. Remove it afterward.
5. Plug it in and choose Yes if Android is up. With Android down, the script only runs if `NEMESIS.emergency` is there.
6. To run it again, unplug the stick, or replace or remove `NEMESIS.data` (the Handler re-arms on a new file identity).

**Open Manager only:** `type=open`, no script required ([Debugging Execution Interface](Debugging-Execution-Interface)).

**Install a zip:** `type=install` and `path=packages/foo.zip` ([Packages](Packages)).

**Update NEMESIS:** `type=update` and `path=` the update zip ([Install Internals](Install-Internals)).

**Package list for the Store:** `type=list` ([Packages](Packages)).

---

## 6. Logs

USB Handler lines go to `/data/nemesis/nemesis.log` and `/data/nemesis/logs/usb-session.log` (`handled type=execute path=... reply=yes|recovery|timeout|unmount`). To copy them, use Manager › **Logs › Copy to USB** (they land in `/storage/usb0/NEMESIS-logs`).
