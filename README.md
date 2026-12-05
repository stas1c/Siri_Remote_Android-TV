# Siri Remote bridge for Android TV (Magisk module)

Use Apple's **Siri Remote (silver, 2nd/3rd generation)** with a rooted Android TV box, including Google Assistant voice search.

Normal Bluetooth pairing doesn't work: the remote hides its buttons behind Apple's own protocol. This module installs a
small privileged app that talks that protocol and turns the remote into an ordinary Android remote.

## Requirements
- Android TV, Android 13 or newer, rooted with Magisk
- For voice: Google Assistant for Android TV (`com.google.android.katniss`)
- Built and tested on a Ugoos SK4 Pro (Amlogic, Android 14). Other boxes should work but are untested.

## Install
1. Magisk app → Modules → Install from storage → `SiriRemoteBridge-v1.2-magisk.zip`, then reboot.
2. Within 5 minutes after boot, hold **Back (<) + Volume Up** on the remote for ~5 s, right next to the box.
   It pairs and connects by itself. Later boots reconnect automatically on the first button press.

## Managing the remote
Open **Siri Remote** from the TV's app list. It shows whether the remote is connected, asleep or pairing, and its
battery level (at 15% or lower the TV also shows a "charge it soon" message), plus:
- **Pair a remote**: scan for 5 min, then hold Back + Volume Up on the remote next to the box.
- **Reconnect**: start the bridge again (also after Disconnect).
- **Disconnect**: stop the bridge until you press Reconnect or reboot.
- **Forget remote**: unpair it. Use this before pairing a different remote.

The same over adb: `adb shell am start-foreground-service -n net.sk4pro.siriremote/.BridgeService` with
`--ez pair true`, `--ez stop true` or `--ez forget true` (no extra = reconnect).

## Buttons
| Remote | Android |
|---|---|
| Click ring up / down / left / right | D-pad (hold to repeat) |
| Click pad centre | OK (hold for long-press, like a regular remote) |
| Back (<) | Back |
| TV | Home |
| Play/Pause | Play/Pause |
| Volume + / − | Volume (hold to repeat) |
| Mute | Mute |
| Power | Sleep (on release) |
| Power, hold ~1 s | Power menu (power off, restart, sleep…) |
| Siri, tap | Menu |
| Siri, hold and speak | Google Assistant voice search |
| Siri, hold and speak while an app's voice search is listening | Your voice goes into that app (e.g. select Nuvio's mic, then hold Siri) |

Not supported: touch-surface swipes.

## How it works
- The app connects to the remote over Bluetooth LE, unlocks its input reports, and subscribes to buttons and microphone only.
- Keys come from a virtual input device named "Siri Remote", registered through Android's `uinput` tool in a root shell.
- Voice: the remote's Opus microphone audio is decoded, converted to 16 kHz, and handed to Google Assistant through the same
  audio-stream interface Google's own TV remote service uses. Assistant builds that ignore that stream and record the
  box's microphone instead (e.g. on Amlogic boxes, where it's an empty placeholder) get the same audio through Android's
  audio-policy injection, which feeds it into their voice-recognition recording.
- Android's own HID host is switched off for the remote: with no kernel HID device behind the remote's empty report map
  it stalled ~50 ms on every report, delivering the 50 frames/s microphone stream at 20/s (speech arrived chopped and
  slowed down, and the Assistant heard nothing).
- Battery: the connection idles at a 15 ms interval with slave latency 30, so the remote's radio sleeps between
  presses yet a press still goes out within 15 ms; it runs at full speed (no latency) only while Siri is held.
  Setting slave latency needs a hidden Android call, allowed for this app by `/system/etc/sysconfig/siriremote-hiddenapi.xml`.
- Google Assistant sometimes gets stuck and pauses every video the moment it starts. The bridge watches the system log
  and restarts the Assistant when it pauses media with no Siri voice query in the 15 s before (also 30 s after a Play
  Services or Assistant update).
- It only acts on devices that expose Apple's remote service, so it can't take over another Bluetooth device by mistake.
- Privileged permissions used: `BLUETOOTH_PRIVILEGED` (Apple's HID data), `START_ACTIVITIES_FROM_BACKGROUND` (opening the Assistant),
  `MODIFY_AUDIO_ROUTING` (voice injection).

## Build
Needs JDK 17 and the Android SDK (platform 34).
```
./build.sh        # -> dist/SiriRemoteBridge-v<version>-magisk.zip
```
Source: `app/` (bridge app), `module/` (Magisk module template; the APK is copied in by the build).

## Troubleshooting
- Log: `adb shell logcat -s SiriBridge`
- Remote doesn't pair: start the pairing command above, keep the remote within a metre, and unplug any Apple TV it was paired with.
- Remote lags or stops responding: check its battery on the Siri Remote screen. A nearly empty remote drops its
  connection a few seconds after every press (`connection state=0 status=8` in the log).

## Uninstall
Remove the module in the Magisk app and reboot, then unpair the remote in Settings → Bluetooth if it's still listed.

## Credits
Button protocol from [Yanndroid/SiriRemote-Linux](https://github.com/Yanndroid/SiriRemote-Linux) (gen-3 branch). The handles
and microphone handling were adapted for the silver remote on Android.
