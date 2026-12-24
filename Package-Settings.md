# Package Settings

> [!NOTE]
> This is the complete reference for a package's own settings (the `[setting.N]` sections). For the overview in context of the rest of a package, see [Packages §7](Packages#7-settings--settingn). Settings need **NEMESIS 1.18.0 or later**.

For people and LLMs who add settings to a NEMESIS package. This page is self-contained: every rule, limit, command,
exit code and error text is here, with complete examples. The same text ships in the source tree as
`NEMESIS Source/examples/package-settings/README.md`, next to a package that has one setting of every type.

- Needs NEMESIS 1.18.0 or newer.
- Platform: a Gen5W head unit with Android 4.4.2 (API 19). Shell scripts run in `mksh` with a small toolbox (see [Shell rules](#shell-rules)).
- The words MUST, MUST NOT, SHOULD and MAY are meant literally.

## 1. The idea in ten facts

1. A package lists its settings in its `NEMESIS.data`, one section `[setting.N]` for each.
2. NEMESIS Manager draws them on the package's page. The package needs no app and no screen of its own.
3. NEMESIS checks every value against the declaration. A value that does not fit is refused, whoever sets it.
4. NEMESIS keeps the values in `/data/nemesis/settings/<package-id>`, one `key=value` on each line. Everybody may read that file.
5. Nobody writes that file directly. Changes go through `nemesis setting set`.
6. The Manager, the package's scripts, its services and its app all use the same values. There is no second copy to keep in step.
7. A package hears of a change in up to four ways: a script (`changed=`), a service that follows (`nemesis setting watch`), a service restart (`applies=service`), a broadcast to its app (`receiver=`).
8. A package can only change its own settings. The owner (the Manager, or a shell) can change those of every package.
9. An update keeps what the owner changed. An uninstall deletes the values.
10. The list of settings is fixed when the package is built. Which of them show can change while it runs (`show-if=`).

### Words used here

| Word | Meaning |
| --- | --- |
| owner | The person who uses the head unit |
| package id | `id=` in `[nemesis]`, such as `my.package` |
| key | The name of a setting for the package, `key=` |
| word | The value of one choice, before the `:` in `choices=` |
| the values file | `/data/nemesis/settings/<package-id>` |
| to tell | To run `changed=`, restart services and send the broadcast after a change |

## 2. Smallest example

`NEMESIS.data`:

```ini
[setting.0]
key=units
type=choice
title=Distance Units
choices=car:Same as the car|km:Kilometers|mi:Miles
```

In any script of the package:

```sh
units=$(nemesis setting get my.package units)   # car, km or mi
```

That is all. The Manager shows the setting, saves it and keeps it over updates.

## 3. Which way to hear of a change

| What reads the value | Use |
| --- | --- |
| A script that starts now and then | Nothing. Read it with `nemesis setting get` each time |
| A service that runs all the time and can react | `nemesis setting watch` in the service |
| A service that reads its values once at its start | `applies=service` on those settings |
| Something that has to be done once for each change (write a file, start or stop something) | `changed=` script |
| The package's own app, also while it is closed | `receiver=`. It starts the app's process for each change |
| The package's own app, only while it is open | Read the values file when the screen opens, and watch it with a `FileObserver`. It costs nothing while the app is closed |
| Code patched into a factory app, which reads values once when that app starts | `applies=restart`, and read the values file in the code |
| An existing file of the package that other code already reads | `changed=` that writes that file, and `read=` that prints it. See [pattern E](#pattern-e-the-package-already-has-a-settings-file) |

They work side by side. Use as few as the package needs.

## 4. `NEMESIS.data`

### 4.1 File rules

- UTF-8. A byte order mark is accepted. LF or CRLF.
- `key=value` lines in `[section]`s. A line that begins with `#` or `;` is a comment. There are no comments behind a value.
- A value goes to the end of its line. Spaces at its ends are dropped.
- A value that begins with `"` goes to the next `"`, and may have line breaks. Inside, write `\"` and `\\`.
- One line or quoted value: 1000 bytes at most. The whole file: 64 KB at most.
- If a line is there twice in a section, the first one counts.
- Text shows as written. `<b>`, `&`, `%`, `$` and `\` mean nothing special. Any language works.
- Several spaces or line breaks in a row show as one space.

### 4.2 `[setting.N]`

`N` is 0 to 255. Settings show in the order of `N`. Gaps are fine, so leave room (0, 1, 2, then 10, 11, 20).

| Line | For which types | Rule | Without it |
| --- | --- | --- | --- |
| `key=` | All. Optional for `heading` | 1 to 32 of `a-z A-Z 0-9 _ -`, not beginning with `-`, unique in the package | Refused |
| `type=` | All | One of the [types](#43-types) | Refused |
| `title=` | All but `hidden` | 1 to 64 characters | Refused |
| `summary=` | All but `heading` and `hidden` | Up to 256 characters | No second line |
| `default=` | All with a value | MUST fit the setting's own rules | See the types |
| `choices=` | `choice`, `multi`, `color` | `word:Name\|word:Name`, 1 to 32 of them | Refused |
| `min=` `max=` `step=` | `slider`, `number`. `min=` and `max=` also `text`, `multi` | See the types | See the types |
| `unit=` | `slider`, `number` | Up to 16 characters, shown behind the number | None |
| `pattern=` | `text` | POSIX extended regular expression, up to 500 characters with each `{n}` written out, and no `{n}` over 255 | Everything fits |
| `hint=` | `text`, `number` | Up to 64 characters. An example of what fits | None |
| `secret=` | `text` | `1`: dots on screen, `***` in the log | `0` |
| `page=` | All but `page` | The key of a setting with `type=page` | On the package's own page |
| `show-if=` | All but `hidden` | See [4.4](#44-show-if-and-pages) | Always shown |
| `applies=` | All with a value | `now`, `connect`, `service` or `restart`. See [4.5](#45-applies) | `now` |
| `run=` | `button` | A script in the package, a relative path without `..` | Refused |
| `button=` | `button` | The word on the button, up to 16 characters | `Run` |
| `confirm=` | `button` | A question before it runs, up to 256 characters | No question |

A line that a type does not use is ignored.

### 4.3 Types

"Accepted" is what `nemesis setting set` takes. "Stored" is what `get`, `watch`, the scripts, the broadcast and the
values file give.

| `type=` | On screen | Accepted | Stored | Default without `default=` |
| --- | --- | --- | --- | --- |
| `checkbox` | A checkbox | `1 0 on off true false yes no` | `1` or `0` | `0` |
| `choice` | The chosen name. Opens a list | One of the words, exactly | The word | The first word |
| `multi` | The chosen names. Opens a list of checkboxes | Words with commas between, any order | Words with commas, in the order of `choices=`, each once. May be empty | Empty |
| `slider` | A slider with − and + | A number | The number, with as many decimals as `step=` has | `min=` |
| `number` | The number. Opens a field | A number | The same | `min=`, or `0` |
| `text` | The text. Opens a field | One line of UTF-8 | The text without spaces at its ends. May be empty | Empty |
| `color` | A colored dot and its name. Opens a list | `#rrggbb` of one of the choices | As written in `choices=` | The first one |
| `app` | The app's name. Opens a list of the installed apps | An Android package name, or empty | The package name, or empty | Empty |
| `info` | A line of text | One line, up to 255 characters | The text | Empty: `summary=` shows |
| `hidden` | Nothing | One line, up to 255 characters | The text | Empty |
| `button` | A button | No value | | |
| `heading` | A heading over what follows | No value | | |
| `page` | A row that opens a page | No value | | |

Rules for each type:

- **choices** (`choice`, `multi`, `color`): the word is 1 to 63 bytes and MUST NOT have a space, `,`, `=`, `"`, `|` or `:`. The name is 1 to 64 characters and MUST NOT have `|`. Both are required: `choices=car|km` is refused. For `color` the word is `#rrggbb`. A word is stored on the unit, so keep it the same over versions and change only the name.
- **multi**: `min=` and `max=` are how many may be ticked. With a `min=`, `default=` MUST tick at least as many. The words together: 766 bytes at most.
- **slider**: `min=` and `max=` are required. `max=` MUST be a whole number of steps from `min=`, at most 1000 steps.
- **slider, number**: `step=` is `1` without it. `step=0.5` gives one decimal, up to three. Write a point, never a comma. A value MUST be a whole number of steps from `min=` (from 0 without `min=`). Up to 12 digits.
- **text**: `min=` and `max=` count characters, 0 to 255. An emoji is one character. With `min=` but without `default=`, empty is still accepted and means "not set". `pattern=` matches a part of the text unless it has `^` and `$`. There is no `\d`: write `[0-9]`. An empty part, as in `(a|)`, is refused.
- **app**: NEMESIS checks only the form, not that the app is installed. It may be uninstalled later.
- **info** and **hidden** belong to the package, not to the owner: `reset` leaves them alone and changes of them are not logged.
- A type this NEMESIS does not know is accepted, keeps its value and does not show. A package may therefore use a type of a newer NEMESIS.

### 4.4 `show-if=` and pages

- `show-if=key=value|value`: shows while the setting `key` has one of these values.
- `show-if=key!=value|value`: shows while it has none of them.
- `show-if=key=`: shows while `key` is empty. `show-if=key!=`: while it is not empty.
- With a `multi`, a value matches if it is ticked.
- `key` MUST be another setting that has a value: not a `button`, `heading` or `page`.
- One condition for each setting. For "and", hang one setting on the other: what hangs on a setting that is not shown is not shown either. A `hidden` setting counts as shown.
- A setting that is not shown keeps its value, and scripts still read it.
- `type=page` opens a page with every setting that names it in `page=`. A page MUST NOT be on another page. A page with nothing to show has no row.
- A heading does not go away by itself when nothing under it shows: give it the same `show-if=`.

To show a setting only on some units, set a `hidden` in `postinstall=` (or in `read=`) and hang the setting on it:

```ini
[setting.40]
key=has-hud
type=hidden

[setting.41]
key=hud
type=checkbox
title=Show in the Head-Up Display
show-if=has-hud=1
```

### 4.5 `applies=`

It says when a change counts. NEMESIS acts on `service`. For the others it only tells the owner.

| `applies=` | What NEMESIS does | What the owner sees |
| --- | --- | --- |
| `now` | Nothing | Nothing |
| `connect` | Nothing | "Takes effect the next time the phone connects." under the setting |
| `service` | Restarts those services of the package that run. A stopped one stays stopped | Nothing |
| `restart` | Remembers the value the setting had at this start of the head unit | "Takes effect after the head unit restarts." under the setting, and a Restart button, until the head unit restarts or the old value is back |

With `applies=restart` the package itself has to keep to the old value until the restart, usually because it reads the
value once at its start.

### 4.6 `[settings]`

All three lines are optional.

| Line | What it is |
| --- | --- |
| `changed=` | A script in the package that runs after each change |
| `read=` | A script in the package that prints the values as they are now. Only for a package that also keeps them somewhere else |
| `receiver=` | A `BroadcastReceiver` of the package's app: `com.example.app/.SettingReceiver` |

## 5. Scripts

| | `changed=` | `read=` | `run=` of a button |
| --- | --- | --- | --- |
| Runs | After a change is saved, once for each setting that changed | When the owner opens the package's page or comes back to it, and with `nemesis setting list --read` | When the button is pressed |
| `$1` | The key | Empty | The key |
| `$2` | The new value | Empty | Not there |
| Time | 10 seconds | 5 seconds | 60 seconds |
| Exit 0 | Applied | What it printed is taken over | The first line it printed shows under the button |
| Other exit | "Saved, but the package could not apply it: " and the first line it printed. The value stays saved | Nothing is taken over, and the log says why | The first line it printed shows as a fault |
| Too slow | It is stopped, and not run for the rest of that change | It is stopped | It is stopped |
| Other changes meanwhile | Wait | Wait | Go on |

For all of them:

- They run as root with `/system/bin/sh`, in the package's folder `/data/nemesis/apps/<package-id>`. The file does not have to be executable.
- `PATH` has `nemesis` and the toolbox. Input is `/dev/null`. Output and errors are read together.
- What they print as the first line can be up to 255 bytes. Write it for the owner: a sentence, no codes.
- What a script leaves running in the background is not waited for.
- `changed=` MUST be done writing its files when it ends.
- `changed=` MUST NOT assume that it runs once: a Reset runs it for each setting that was not at its default, with the default as `$2`.
- When `changed=` runs, the values file already has all values of that change.
- `nemesis setting set` inside `changed=` and `read=` only saves, so it cannot go round in circles. In a button's script it tells like any other change.
- `read=` prints `key=value` lines, only for what it knows. A line that does not fit the declaration is left out and logged. What it changes is not told to `changed=`, to services or to the app. `watch` prints it.

## 6. Commands

| Command | What it does | Exit |
| --- | --- | --- |
| `nemesis setting get <id> <key>` | Prints the value | 0, or 1 |
| `nemesis setting set <id> <key> <value> [<key> <value>]...` | Sets one or more: all of them, or none if one does not fit. Then tells | 0, 1, or 2 |
| `nemesis setting set --quiet <id> ...` | The same, without telling | 0, or 1 |
| `nemesis setting reset <id> [<key>]` | Back to the default, one or all but `info` and `hidden` | 0, 1, or 2 |
| `nemesis setting run <id> <key>` | Presses a button and prints what shows under it | What the script ended with |
| `nemesis setting watch <id>` | Prints `key=value` for every setting, then again for each change, until its reader or the package is gone. Uses no processor while it waits | 0, or 1 |
| `nemesis setting list [--read] <id>` | What the Manager draws. See [6.1](#61-output-of-list) | 0, or 1 |

Exit codes: 0 done; 1 not done, and why is printed; 2 saved, but the package could not apply it.

- `set` and `reset` print `ok` as their last line, except inside a script of the package. In a root shell there are log lines with a date before it: go by the exit code, and show only the last line.
- Setting the value it already has does nothing and tells nobody.
- Quote every value: `nemesis setting set my.package name "$name"`.
- Every change is written to the storage. Set an `info` when it changes, not on a timer.
- An app can set up to 14 settings in one command. More need a second one.

### 6.1 Output of `list`

One block for each setting that shows now. In a value, `%25` is `%`, `%7C` is `|`, `%0D` and `%0A` are line breaks.

```text
busy=0
[units]
type=choice
title=Distance Units
choices=car:Same as the car%7Ckm:Kilometers%7Cmi:Miles
value=km
changed=1
```

`busy=1`: the package is being installed, updated or removed. `changed=1`: not at its default. `pending=1`: waits for a
restart. A `secret=1` is not hidden here.

## 7. The values file

`/data/nemesis/settings/<package-id>`, readable by every app and script:

```text
# my.package: written by NEMESIS. To change one: nemesis setting set my.package <key> <value>
#changed units
units=km
volume=60
```

- It has every setting with a value, also those at their default, so a reader needs no defaults of its own while the file is there.
- A reader MUST skip lines that begin with `#`, take a line apart at its first `=`, and have a fallback for a missing file or key.
- A reader MUST NOT run it with `.` or `eval`: a text can hold anything.
- It is replaced as a whole by a rename, so a reader never sees half of it. A `FileObserver` has to watch the folder for `MOVED_TO`, not the file.
- Nobody but NEMESIS MAY write or delete it. On ext4 it is protected even against root (`Permission denied`, `Operation not permitted`).
- `secret=1` does not encrypt. Do not keep a password there that must stay secret.

## 8. What happens when

### 8.1 After a change by the owner

1. NEMESIS checks the value. If it does not fit, nothing changes and the Manager says why.
2. It saves the file. Every `watch` prints the new line.
3. It runs `changed=`, once for each setting that changed, one after another.
4. It restarts the running services, if one of the changed settings has `applies=service`.
5. It sends the broadcast. Nothing waits for that.

The next change of the same package waits until step 4 is over, for 15 seconds at most.

### 8.2 Over the life of the package

| | What happens to the values |
| --- | --- |
| First install | `preinstall`, then all at their defaults, then `postinstall`, then the services start. What `postinstall` sets is how things are, and no restart is asked for |
| Update | What the owner changed stays if it still fits. The others take the new version's defaults. Of a `multi`, the choices that are still there stay ticked. All of that is done before `postinstall` runs |
| A setting that is gone in the new version | Its value is lost, also if a later version has it again |
| An update that fails | The old version is back, with its values |
| Uninstall | The scripts `preuninstall` and `postuninstall` can still read them. Then the file is deleted |
| The file is lost | It comes back with the defaults when the package's page is opened |
| The package is being installed, updated or removed | Only its own install scripts can change them. Others get "the package is being installed, updated or removed" |

An install with a mistake in these sections is refused before anything changes, with the section and the reason.

### 8.3 Who may change what

| Who | Its own settings | Those of another package |
| --- | --- | --- |
| The Manager, a shell | | Yes |
| A script or service of a package | Yes | No |
| An app that is in a package's `[app.N]` with its `package=` | Yes | No |
| Any other app | | No |

Everybody can read all of them. This keeps packages from changing each other's settings by mistake. It is no defence
against a script that sets out to get round it: scripts of packages are root.

## 9. What the Manager shows

- The settings stand on the package's page above its details, in the order of `N`, under a line with a Reset button. Reset asks first, and is only usable while something is not at its default.
- `choice`, `multi`, `number`, `text`, `color`, `app` and `page` open in the right column of the page. Back goes one step.
- A name or a summary that is too long for its line wraps. On an 8-inch unit a title takes a second line from about 25 characters.
- While a change takes longer than 0.7 seconds, its row says so.
- A change from elsewhere shows within half a second while the page is open.

Texts SHOULD follow the Manager's: titles in Title Case ("Distance Units"), summaries as sentences, no abbreviations, no
exclamation marks. Say what the setting does, not how.

## 10. Patterns

### Pattern A: a service that follows

```sh
#!/system/bin/sh
export PATH=/data/nemesis/bin:/system/bin:/system/xbin
nemesis setting watch my.package | while IFS= read -r line; do
    key=${line%%=*}
    value=${line#*=}
    case $key in
        volume) set_volume "$value" ;;
        units) set_units "$value" ;;
    esac
done
```

It gets every value once at its start, so it needs no other reading. The loop ends with the service.

### Pattern B: a service that reads once

```ini
[setting.5]
key=server
type=text
title=Server Address
applies=service
```

```sh
server=$(nemesis setting get my.package server)
[ -n "$server" ] || exit 0
exec ./bin/daemon "$server"
```

Only a running service is restarted. If the service has ended because a setting was empty or off, start it in `changed=`:
`nemesis service start my.package/<service name>`.

### Pattern C: code patched into a factory app

Declare `applies=restart`, and read the values file once, the first time the code needs it:

```java
private static final boolean ON = !"0".equals(read("enabled"));

/** The key's value, or null without one: then the code's own default counts. */
private static String read(String key) {
    java.io.BufferedReader r = null;
    try {
        r = new java.io.BufferedReader(new java.io.InputStreamReader(
                new java.io.FileInputStream("/data/nemesis/settings/my.package"), "UTF-8"));
        for (String line; (line = r.readLine()) != null; )
            if (line.startsWith(key + "=")) return line.substring(key.length() + 1);
    } catch (java.io.IOException e) {
        // no file: NEMESIS is older than 1.18.0, or the package is not installed
    } finally {
        if (r != null) try { r.close(); } catch (java.io.IOException e) { }
    }
    return null;
}
```

### Pattern D: the package's own app

Changing one, never on the main thread:

```java
static boolean set(String key, String value) {
    try {
        Process p = new ProcessBuilder("/system/xbin/nemesis", "setting", "set", "my.package", key, value)
                .redirectErrorStream(true).start();
        java.io.InputStream in = p.getInputStream();
        while (in.read() >= 0) { }
        int rc = p.waitFor();
        return rc == 0 || rc == 2; // 2: saved, but changed= could not apply it
    } catch (Exception e) {
        return false;
    }
}
```

Hearing of one while the app is open:

```java
private final android.os.FileObserver watch =
        new android.os.FileObserver("/data/nemesis/settings", android.os.FileObserver.MOVED_TO) {
    public void onEvent(int event, String name) {
        if ("my.package".equals(name)) handler.post(reload); // not the main thread here
    }
};
// startWatching() in onResume, together with one reload; stopWatching() in onPause
```

Hearing of one also while it is closed, with `receiver=com.example.app/.SettingReceiver` in `[settings]`:

```java
public class SettingReceiver extends android.content.BroadcastReceiver {
    @Override
    public void onReceive(android.content.Context c, android.content.Intent i) {
        String units = i.getStringExtra("units"); // null: this one did not change
        if (units != null) apply(c, units);
    }
}
```

- Action `com.nemesis.action.SETTING_CHANGED`. Extras, all strings: `nemesis.id`, and each changed key with its value.
- Declare the receiver with `android:exported="false"`. It gets the broadcast all the same, and no other app can send it one.
- Of several quick changes of one setting maybe only the last arrives. More than 100 changed at once come in several broadcasts.
- One that is missed is not sent again. Read the values file when the app starts as well.

### Pattern E: the package already has a settings file

The package's code reads `/data/nemesis/my.package.conf` with lines such as `size=80`, and that has to stay so.

`NEMESIS.data`:

```ini
[nemesis]
postinstall=scripts/post.sh

[settings]
changed=scripts/changed.sh
read=scripts/read.sh
```

`scripts/changed.sh` writes one value into the file:

```sh
#!/system/bin/sh
F=/data/nemesis/my.package.conf
{
    [ -f $F ] && while IFS= read -r l || [ -n "$l" ]; do
        case $l in "$1="*) ;; *) print -r -- "$l" ;; esac
    done < $F
    print -r -- "$1=$2"
} > $F.new && chmod 644 $F.new && mv $F.new $F || { echo "The value could not be written."; exit 1; }
```

`scripts/read.sh` prints them as they are, for a file that something else may change too:

```sh
#!/system/bin/sh
[ -f /data/nemesis/my.package.conf ] && cat /data/nemesis/my.package.conf
exit 0
```

`scripts/post.sh` brings the old values over when the package with settings is installed for the first time:

```sh
#!/system/bin/sh
F=/data/nemesis/my.package.conf
[ -f $F ] || exit 0
while IFS= read -r l || [ -n "$l" ]; do
    case $l in size=*|units=*) nemesis setting set my.package "${l%%=*}" "${l#*=}" ;; esac
done < $F
exit 0
```

One command for each value: in one command for all of them, a single value that does not fit would keep out the others.

## 11. A complete package

It has most of what a package needs. Every file is here.

`NEMESIS.data`:

```ini
[nemesis]
version=1.2
id=my.package
name=My Package
type=service
package-version=1.0.0
short-desc="Shows how settings work."
os=any
models=any
postinstall=scripts/post.sh
postuninstall=scripts/postun.sh

[service.0]
name=follower
kind=sh
path=svc/follower.sh
uid=root
mode=restart

[settings]
changed=scripts/changed.sh

[setting.0]
key=enabled
type=checkbox
title=Spoken Directions
summary=Speaks each turn before it comes.
default=1

[setting.1]
key=volume
type=slider
title=Volume
min=0
max=100
step=5
unit=%
default=60
show-if=enabled=1

[setting.2]
key=units
type=choice
title=Distance Units
choices=car:Same as the car|km:Kilometers|mi:Miles
show-if=enabled=1

[setting.3]
key=cluster
type=checkbox
title=Show in the Cluster
applies=restart

[setting.10]
type=heading
title=Report

[setting.11]
key=server
type=text
title=Server Address
summary=The computer that receives the report.
pattern=^[0-9]{1,3}(\.[0-9]{1,3}){3}$
hint=192.168.1.20

[setting.12]
key=send
type=button
title=Send Report
summary=Sends what was recorded so far.
button=Send
run=scripts/send.sh
confirm=Send the report now?
show-if=server!=

[setting.13]
key=status
type=info
title=Last Change
summary=None yet.

[setting.20]
key=has-hud
type=hidden

[setting.21]
key=hud
type=checkbox
title=Show in the Head-Up Display
show-if=has-hud=1
```

`scripts/post.sh`:

```sh
#!/system/bin/sh
# Before the services start. changed= is not called for what an install script sets.
hud=0
[ -e /data/nemesis/my.package.has-hud ] && hud=1
nemesis setting set my.package has-hud $hud
exit 0
```

`scripts/changed.sh`:

```sh
#!/system/bin/sh
# $1 is the key, $2 its new value. The first line printed shows when this ends with anything but 0.
case $1 in
    server)
        case $2 in 0.*) echo "An address cannot begin with 0."; exit 1 ;; esac ;;
esac
nemesis setting set my.package status "$1 is now $2"
```

`scripts/send.sh`:

```sh
#!/system/bin/sh
server=$(nemesis setting get my.package server)
[ -n "$server" ] || { echo "Enter a server address first."; exit 1; }
echo "The report was sent to $server."
```

`scripts/postun.sh`:

```sh
#!/system/bin/sh
# NEMESIS deletes the values. What the package wrote itself is its own to delete.
rm -f /data/nemesis/my.package.log
exit 0
```

`svc/follower.sh`:

```sh
#!/system/bin/sh
export PATH=/data/nemesis/bin:/system/bin:/system/xbin
nemesis setting watch my.package | while IFS= read -r line; do
    print -r -- "$line" >> /data/nemesis/my.package.log
done
```

Build it from the NEMESIS repository. The tool finds most mistakes on the PC:

```sh
python3 "NEMESIS Source/tools/make_nemesis_package.py" my.package -o my.package.zip
```

## Shell rules

The unit's shell is `mksh` with Android 4.4's toolbox.

- Not there: `printf`, `sed`, `awk`, `head`, `tail`, `tr`, `cut`, `wc`, `stat`, `find`, `timeout`. Use shell expansions (`${v%%=*}`, `${v#*=}`) and `while read`.
- There: `cat`, `cp`, `mv`, `rm`, `mkdir`, `chmod`, `chown`, `ls`, `grep`, `cmp`, `md5`, `touch`, `sleep`, `ps`, `kill`, `getprop`, `log`.
- `mv` takes no options: `mv -f` fails.
- `grep` knows `a|b` only with `-E`. Without it, `a\|b` finds nothing.
- Print a value with `print -r -- "$value"`. `echo` turns a `\n` in it into a line break.
- Numbers in `$(( ))` have 32 bits, and something that is not a number ends the script.
- Files have LF line ends and begin with `#!/system/bin/sh`.

## 12. Limits

| What | Limit |
| --- | --- |
| Settings in a package | 256 |
| `NEMESIS.data` | 64 KB |
| One line or quoted value in it | 1000 bytes |
| Key | 32 characters |
| Title, name of a choice, `hint=` | 64 characters |
| Summary, `confirm=` | 256 characters |
| `unit=`, `button=` | 16 characters |
| Choices of one setting | 32 |
| Word of a choice | 63 bytes |
| Steps of a slider | 1000 |
| Decimals | 3 |
| Digits of a number | 12 |
| Any value | 255 characters |
| `pattern=` | 500 characters with each `{n}` written out, `n` up to 255 |
| Time for `changed=`, `read=`, a button | 10, 5 and 60 seconds |
| Settings an app can set in one command | 14 |

## 13. Messages and what they mean

At the install, behind `invalid package metadata: [setting.N] <key>:`. The packaging tool finds the same mistakes and
words some of them differently.

| Message | Fix |
| --- | --- |
| `bad or missing key=, 1 to 32 of a-z A-Z 0-9 _ -` | No points or spaces in a key |
| `its key is there twice` | Keys are unique in the whole package, over all pages |
| `type= is missing`, `title= is missing` | Add it. A title of spaces alone counts as missing |
| `default=... does not fit it` | The default has to pass the setting's own rules. A `multi` with `min=` needs one |
| `bad choice 2, want word:Name` | A word has a space, `,`, `=` or `"`, or the name is missing |
| `choices= is missing`, `it has more than 32 choices`, `it has the choice ... twice` | As it says |
| `a slider needs min= and max=` | Add both |
| `max is not a whole number of steps from min` | Change `max=` or `step=` |
| `min=... does not go with its step` | As many decimals in `step=` as in `min=` and `max=` |
| `min, max and step are written with a point, not a comma` | `0.5`, not `0,5` |
| `show-if=... does not name another setting's value` | The key is wrong, is its own, or is a button, heading or page |
| `page=... is no setting of type page`, `a page cannot be on another page` | As it says |
| `pattern= is no regular expression, or over 500 characters with its {} written out` | Also for a `{n}` over 255 and for an empty part. Check less, and let `max=` do the counting |
| `run= is not a script in the package`, `[settings] changed= is not a script in the package` | A relative path without `..` |
| `[settings] receiver= is not a component` | `com.example.app/.SettingReceiver` |

When a value is set, behind `Not changed: `

| Message | Meaning |
| --- | --- |
| `<id> has no setting <key>` | A wrong key, or a button, heading or page |
| `"..." is not one of the choices` | Give the word, not the name |
| `enter a number from ... to ...`, `enter a number in steps of ...`, `enter ... to ... characters`, `enter at most ... characters`, `choose at least ...`, `it should look like this: ...` | It does not fit. The owner sees the same text |
| `only the package itself and the owner can change its settings` | Another package asked |
| `the package is being installed, updated or removed. Try again when that is done` | A job of the package runs |
| `the package is still busy with the last change` | `changed=` of an earlier change took longer than 15 seconds |

`Saved, but the package could not apply it: ...` comes from `changed=`: the script ended with something other than 0, took
too long, or is missing. `nemesis.log` in `/data/nemesis` has every change and every script that failed.

## 14. Common mistakes

1. Writing `/data/nemesis/settings/<id>` directly. Use `nemesis setting set`.
2. Asking for the values on a timer. Use `watch`, `changed=`, or a `FileObserver`.
3. A `watch` in `changed=` or in a button. It never ends, so the script is stopped for taking too long. It belongs in a service.
4. Setting an `info` every second. Every change is written to the storage.
5. Declaring `applies=service` and expecting it to start a stopped service.
6. Renaming the word of a choice in a new version. The owner's choice no longer fits and falls back to the default. Change only the name.
7. Changing a key in a new version. That is a new setting, and the old value is lost. Bring it over by a file the package writes itself in `changed=`.
8. Giving defaults in two places. The declaration has them, and code needs one only for the case that the file is not there.
9. Using `. /data/nemesis/settings/<id>` in a script.
10. Setting several values in `postinstall` with one command. One that does not fit keeps out all of them.
11. Leaving a heading without `show-if=` over settings that all have one.
12. Using a settings command without a fallback in a package that also installs on NEMESIS 1.17: the sections are ignored there and `nemesis setting` fails. To need 1.18.0, add `usb-handler@>=1.18.0` to `depends=`.

## 15. What is not possible

- Settings, titles or choices that are made while the package runs. The list is fixed in `NEMESIS.data`; use `show-if=` with a `hidden` for what depends on the unit.
- Settings of one package on the page of another one.
- A condition on two settings in one `show-if=`, or on more or less than a number.
- A page on a page.
- Values longer than 255 characters, lists of any length, pictures, dates and times.
- Keeping values over an uninstall. A package that wants that keeps a file of its own, see pattern E.

## 16. Before a release

- [ ] The packaging tool reports no error and no warning about settings.
- [ ] Each key and each word of a choice is one that can stay for good.
- [ ] Each setting works at its default, and after Reset.
- [ ] `changed=` ends within a second or two, and prints a sentence when it fails.
- [ ] The code has a fallback for a missing values file.
- [ ] An update from the last released version keeps what the owner had changed.
- [ ] Titles fit an 8-inch unit in two lines at most.
- [ ] Settings with `applies=restart` really change nothing before the restart.

To try it on a unit or an emulator, in a root shell:

```sh
nemesis install /data/local/tmp/my.package.zip
nemesis setting list my.package
nemesis setting set my.package volume 80 units km
nemesis setting set my.package units furlong     # Not changed: "furlong" is not one of the choices
cat /data/nemesis/settings/my.package
nemesis setting reset my.package
```
