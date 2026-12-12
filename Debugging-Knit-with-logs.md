When Knit misbehaves, a bug report that says what happened is a good start, but it rarely says why. Two phones that won't link, a picture that crawls, a call that drops: the explanation is usually in what the radios did, and the phone can record that. This guide is for testers and contributors who want to capture that evidence, read it themselves, or send it to the people fixing the problem.

It covers four sources, roughly in the order to reach for them:

1. [Knit's Diagnostics screen](#diagnostics-in-the-app): crash reports and the field log. No computer needed.
2. [The developer view](#the-developer-view), in debug and testers' builds.
3. [adb logs](#adb-logs-logcat-and-bug-reports): `logcat` and `adb bugreport`, from a computer.
4. [Bluetooth HCI snoop logs](#bluetooth-hci-snoop-logs), for Bluetooth problems below the app.

If you only have a minute, send the field log. It answers most "why didn't these two phones connect?" questions on its own, and it's built to be safe to share.

*Checked against Knit 2.14.0.*

## What each source can reveal

The four sources aren't equally private. Know what you're sending before you attach it anywhere public.

| Source | Names, messages or contacts? | Device addresses? | Fine for a public issue? |
| --- | --- | --- | --- |
| Crash report | No: ids, names and message text are removed before you see it | No | Yes, after reading it over |
| Field log | No: other phones appear as short codes like `p3f9a01c2` | No | Yes |
| Developer view | Shown on screen only; nothing saved or sent | — | Screenshots: check them first |
| logcat or bug report | Anything any app on the phone logged | Yes | **No**: send it privately |
| HCI snoop log | Every Bluetooth packet the phone sent or received, from every app | Yes | **No**: send it privately |

Knit never uploads any of these itself. Each one leaves the phone only when you share it.

## Diagnostics in the app

Open it from the chat list's **⋮** menu → **Diagnostics**. The **Reports and logs** section holds the two things a maintainer is most likely to ask you for.

### Last crash

When Knit closes unexpectedly, it saves a report on the phone. App-not-responding events (ANRs) are picked up from Android the next time Knit starts and saved the same way. Open **Last crash** to see the report, then:

- **Report on GitHub** opens a pre-filled issue form. GitHub issues are public, so read the report over first.
- **Copy**, **Share as a file** or **Send to a chat** send it privately instead.
- **Delete** removes every saved report.

Not every crash can be recorded: a crash in native code, or Android killing the app, can leave nothing behind. If Knit closed and no new report turned up, write down what you were doing and roughly when. The [adb logs](#adb-logs-logcat-and-bug-reports) can fill the gap.

### Field log

The field log is a three-day record of how the phone's radios behaved: when links to other phones came and went, how strong they were, how fast files moved, which relays connected and how calls went. It's off until you turn it on.

1. In Diagnostics, open **Field log** and turn on **Keep a field log**.
2. Use Knit as you normally would, or reproduce the problem. Entries appear once the mesh has run for about a minute, and they're saved once a minute, so wait a minute after the problem before you export.
3. Tap **Share as a file** or **Send to a chat**. The file's header gives the app version, the phone model and the Android version.

The log holds at most 4 MiB and nothing older than 72 hours, and it's never included in a backup. **Clear**, or turning the switch off, deletes it, and other phones get new codes from then on.

If the problem is between two phones, send both phones' logs from the same period. You don't need to note the time: the reader lines two logs up by matching the links and calls the phones had with each other.

#### Reading a field log yourself

Each line is a small JSON object, and [`docs/FIELD_LOG.md`](https://github.com/getknit/knit/blob/main/docs/FIELD_LOG.md) lists every event and field. The repository also has a reader, [`scripts/fieldlog.py`](https://github.com/getknit/knit/blob/main/scripts/fieldlog.py), which needs only Python 3:

```sh
python3 scripts/fieldlog.py check   knit-fieldlog.txt            # is the file well formed?
python3 scripts/fieldlog.py summary knit-fieldlog.txt            # a summary per radio and per phone
python3 scripts/fieldlog.py pair    phone-a.txt phone-b.txt      # line up two or more phones' logs
```

`pair` works out the clock offset between each two logs and which code is which phone, then prints one merged timeline per shared call, with the radio links between the two phones beside it.

## The developer view

The developer view adds two things to the app:

- **A status line over every screen**, showing the radios, how many links each holds, and an **Events** console of what the radios are doing right now.
- **A message inspector** at the foot of a message's details: the facts this phone holds about that message, such as the radio it arrived on. A fact the phone doesn't have shows as `—`; it's never guessed.

It only reads what the phone already holds. It saves nothing, sends nothing and never shows key material. The Events console is kept in memory while the view is on and is gone when you turn it off.

### Turning it on

The developer view exists only in builds made with it. Debug builds have it. Release builds from Google Play, F-Droid and GitHub don't, but a maintainer can make a testers' build that does (`-PdevView=true`).

In a build that has it, scroll to **Debug options** at the bottom of Diagnostics and turn on **Developer view (debug)**. It's off by default.

### The other debug options

A debug build's **Debug options** also holds switches for narrowing a problem down. Some survive a restart, so put them back when you're done.

| Option | What it's for |
| --- | --- |
| **Bluetooth link limit (debug)** | Cap how many Bluetooth links the phone holds, to test a crowded mesh with a few phones |
| **Long-range Bluetooth** | Hold every link on Coded or 1M instead of Auto, to compare range |
| **Wi-Fi Aware (debug)** | Run the mesh on Bluetooth alone. Stays off after a restart |
| **Wi-Fi Direct calls (debug)** | Send a nearby call over the Internet path (STUN and TURN), as if the phones were far apart |
| **Save walkie clips (debug)** | Save every walkie burst's audio and transcript, unencrypted, to Android/data, for testing speech recognition |
| **Rotating ID reader** | Show how the phone resolves nearby phones' [rotating tags](Rotating-tags-in-the-Bluetooth-advert) |

## adb logs: logcat and bug reports

Reach for these when the field log shows *that* something went wrong but not *why*, or when a crash left no report.

### Setting up Android's developer options

1. Open **Settings → About phone** and tap **Build number** seven times. On some phones it's under **Software information**. Enter your PIN if asked, and Android tells you you're now a developer.
2. Open **Settings → System → Developer options** and turn on **USB debugging**. Android 11 and later can use **Wireless debugging** instead.
3. In the same screen, set **Logger buffer sizes** to **16M**. On many phones the default holds only a few minutes of a busy mesh.
4. Install Android's [platform tools](https://developer.android.com/tools/releases/platform-tools) on your computer, connect the phone, accept the **Allow USB debugging?** prompt, and check that `adb devices` lists it.

Menu names vary between manufacturers. Turn USB debugging off again when you're done if you don't otherwise use it.

### Capturing logcat

Clear the log, reproduce the problem, then save everything:

```sh
adb logcat -c                                  # start empty, so the file begins at your repro
# … reproduce the problem …
adb logcat -d -v epoch > knit-logcat.txt       # save it all, with Unix timestamps
```

Save the whole log, not only Knit's lines: the system's Bluetooth, Wi-Fi Aware and power-management lines are often the explanation. `-v epoch` timestamps line up with snoop logs and with the repository's scripts. To watch Knit's own lines live:

```sh
adb logcat -v epoch --pid="$(adb shell pidof -s app.getknit.knit)"
```

These tags are a good place to start searching:

| Area | Tags |
| --- | --- |
| The mesh | `MeshManager`, `MeshService`, `CompositeMeshTransport` |
| Bluetooth | `BluetoothMeshTransport`, `BleSideChannel`, and the system's `bt_*` and `BluetoothGatt` lines |
| Wi-Fi Aware | `WifiAwareTransport`, and the system's `WifiAware*` lines |
| LoRa boards | `MeshtasticGatt`, `MeshtasticLink`, `MeshcoreGatt`, `MeshcorePlane` |
| Internet relays | `ScopeSync`, `MeshScope` |
| Calls and walkie | `KnitCall` |
| Direct file sends and peer updates | `KnitTransfer`, `KnitUpdate` |
| Storage | `SqlCipherKey`, `StorageGate`, `RestoreApplier` |

For a problem between two phones, capture both over the same period.

### A full bug report

`adb bugreport` gathers logcat, Android's own state dumps, ANR traces and, if it's on, the Bluetooth snoop log into one zip:

```sh
adb bugreport knit-bugreport.zip
```

It takes a few minutes. It's the most complete thing you can send and the least private, so send it to a maintainer directly, never to a public issue.

## Bluetooth HCI snoop logs

A snoop log records every packet between Android's Bluetooth software and the Bluetooth chip. It answers questions nothing above it can: whether the phone really advertised, when a link's speed or packet size changed and which side asked, whether the chip refused something without telling the app, and where a slow file transfer's time went.

### Turning it on

1. Set up Android's developer options as [above](#setting-up-androids-developer-options).
2. In **Developer options**, find **Enable Bluetooth HCI snoop log**. Recent Android versions offer **Disabled**, **Enabled Filtered** and **Enabled**. **Enabled** keeps whole packets, which a file-transfer analysis needs. **Enabled Filtered** drops most of what's inside them: more private, less useful.
3. Turn Bluetooth off and on again, or restart the phone. The setting takes effect only then.
4. Reproduce the problem.

The phone records until you set it back to **Disabled** and toggle Bluetooth again. On a busy mesh the file rolls over, so collect it soon after the problem.

### Getting the file off the phone

The snoop log sits in a system folder adb can't read directly, so it comes out inside a bug report:

```sh
adb bugreport knit-bugreport.zip
unzip -o knit-bugreport.zip 'FS/data/misc/bluetooth/logs/*' -d knit-snoop
ls knit-snoop/FS/data/misc/bluetooth/logs/
```

Keep `btsnoop_hci.log` and, if it's there, `btsnoop_hci.log.last`, the file Android rolled out before it. Some manufacturers store the log elsewhere; if that folder is empty, search the zip for `btsnoop`. Save a logcat with `-v epoch` from the same period too: it's how the tools tell which connection was which.

### Reading it

- [Wireshark](https://www.wireshark.org/) opens `btsnoop_hci.log` directly. Filters such as `bthci_cmd`, `bthci_evt`, `btle` and `btl2cap` narrow it down.
- On Linux, `btmon -r btsnoop_hci.log`, from BlueZ, prints it as text.
- [`scripts/btsnoop-drain.py`](https://github.com/getknit/knit/blob/main/scripts/btsnoop-drain.py) reports, for each connection, which phone opened it and with what settings, every speed and packet-size change, and why a file moved slowly, with a verdict such as `host-starved`, `dle-limited` or `controller-scheduled`:

  ```sh
  python3 scripts/btsnoop-drain.py summary \
      btsnoop_hci.log btsnoop_hci.log.last \
      --logcat knit-logcat.txt --offset auto
  ```

  For a transfer between two phones, give it both phones' snoop logs and logcats: only the sender's snoop log shows what was waiting to go out. The verdict is a reading aid, so check the numbers behind it. `--help` lists the options for picking a time window and printing a timeline.

Set the snoop log back to **Disabled** when you're done. A full snoop log holds everything every app sent over Bluetooth, headphones and watches included.

## What to send

| Problem | Send |
| --- | --- |
| A crash or freeze | The **Last crash** report; if there isn't one, a logcat or bug report from right after |
| Two phones won't link, or keep dropping | Both phones' field logs; both logcats if asked |
| A slow picture or file over Bluetooth | Both field logs, then both phones' snoop logs and logcats from one transfer |
| Calls or walkie | Both field logs; both logcats for audio problems |
| Internet relays | The field log: its `spool_*` lines record the relay's answers |
| A LoRa board | The field log's `lora` lines, and logcat searched for the LoRa tags |

Whatever you send, add the phone models, Android versions and Knit versions (Settings → **About Knit**), and roughly when the problem happened. Report it on [Issues](https://github.com/getknit/knit/issues), and send anything private to a maintainer directly.

## Going deeper

- [`docs/FIELD_LOG.md`](https://github.com/getknit/knit/blob/main/docs/FIELD_LOG.md) documents every field log event, what is never in the log, and how `fieldlog.py pair` lines two phones up.
- [The radios Knit uses](The-radios-Knit-uses) explains the Bluetooth, Wi-Fi Aware and LoRa behavior these logs record.
- [Rotating tags in the Bluetooth advert](Rotating-tags-in-the-Bluetooth-advert) explains why a snoop log shows a different advert every 15 minutes.
- [`SECURITY.md`](https://github.com/getknit/knit/blob/main/SECURITY.md) says how to report a security problem privately. Don't put one in a public issue.
