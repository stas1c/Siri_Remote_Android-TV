# Changelog

## Known issues
- After Bluetooth is switched off and on, the bridge doesn't reconnect to the remote by itself. Reboot the box, or
  restart the service: `am start-foreground-service -n net.sk4pro.siriremote/.BridgeService` (after `am force-stop`).

## 1.9 — 2026-12-05
- Much lower remote battery drain. The connection ran at full speed all the time (15 ms, no slave latency), so the
  remote's radio woke ~67 times a second for as long as it stayed connected. It now idles with slave latency 30
  (wakes ~2 times a second) and switches to full speed only while Siri is held for voice. Buttons still go out at
  the next 15 ms event, so they're as quick as before.
- The module adds `/system/etc/sysconfig/siriremote-hiddenapi.xml`, which lets the bridge use Android's hidden
  `BluetoothGatt.requestLeConnectionUpdate` (the only way to set slave latency).

## 1.8 — 2026-12-05
- Remote battery level: shown on the Siri Remote screen, and a "charge it soon" message pops up on the TV at 15% or
  lower (at most once an hour). A nearly empty remote doesn't warn you itself: it drops its connection seconds after
  every press, which feels like heavy lag or a dead remote.
- Fixed the remote sometimes not responding after a reboot: two start requests at boot could open two connections
  whose setups got in each other's way.
- Declares the notification permission the module already tried to grant, so Android shows the bridge's messages.

## 1.7 — 2026-11-14
- Restarts Google Assistant whenever it pauses a video with no Siri voice query in the 15 s before: that's the stuck
  Assistant from 1.5, which also shows up without any update (seen in SmartTube). Press Play once and the video goes
  on. Saying "pause" by voice still works. Needs root (`su`) for reading the system log.

## 1.6 — 2026-11-05
- Holding Power (about a second) opens Android's power menu (power off, restart, sleep…). A quick press still puts the
  box to sleep, now when the button is released.

## 1.5 — 2026-11-03
- Restarts Google Assistant 30 s after Google Play Services or the Assistant updates in the background. Such an update
  kills the Assistant mid-session, and it could come back stuck "listening", pausing any video the moment it started
  (seen in Nuvio). Manual fix if it ever happens anyway: `am force-stop com.google.android.katniss`.

## 1.4 — 2026-11-02
- Voice search inside apps: hold Siri while an app's own voice search is listening (e.g. select Nuvio's mic button)
  and your voice goes into that app instead of opening the Assistant. Works with any app using Android's speech
  recognizer. With no app listening, Siri opens the Assistant as before.

## 1.3 — 2026-11-02
- Voice search now works on boxes where it heard nothing (Amlogic, e.g. Ugoos SK4).
  - Android's HID host is switched off for the remote. With nothing behind the remote's empty report map it stalled
    ~50 ms on every report, so the microphone arrived at 20 of its 50 frames per second: speech came through chopped
    and slowed down.
  - The decoded voice is fed straight into the Assistant's voice recording (Android audio-policy injection), for
    Assistant builds that ignore the audio stream handed to them and record the box's microphone instead, which on
    these boxes is an empty placeholder. Needs the new privileged permission `MODIFY_AUDIO_ROUTING`.
- Voice level lowered 12 dB: the remote's decoded speech was clipping.
- Downsampling to 16 kHz follows the decoder's reported output rate instead of assuming 48 kHz.

## 1.2 — 2026-11-01
- Settings screen ("Siri Remote" in the app list): pair, reconnect, disconnect, forget the remote, and see its status.

## 1.1 — 2026-10-30
- Click-pad OK stays pressed for as long as you hold it, so Android's long-press works like on a regular remote.
- Fixed key injection stalling: the root shell's output is now read instead of being left to fill up.
- Fixed a key sometimes ignoring its next press (no more releases sent for keys that aren't down).

## 1.0 — 2026-10-29
- First release: Apple Siri Remote (silver, 2nd/3rd gen) on rooted Android TV as a Magisk module.
- Buttons through a virtual "Siri Remote" input device; Siri tap = Menu, hold Siri = Google Assistant voice search.
