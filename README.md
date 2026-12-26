# Tick & Purr

A clockwork cat sleeps on a table in your room. Take out her clockwork, repair it with your own hands, wind it up, and she wakes. A mechanical puzzle for PICO OS 6, made for the PICO Space Program.

![The table in the room](table.jpg)
![Asleep](asleep.jpg)
![Repair](repair.jpg)
![Awake](awake.jpg)

**Download:** [tick-and-purr-1.0-release.apk](../../releases/latest) (under Releases)

This page holds the finished app and these instructions, not the source code.

## Install and play

1. Install `tick-and-purr-1.0-release.apk` in the PICO Emulator or on a device with PICO OS 6:
   `pico-cli app install tick-and-purr-1.0-release.apk --replace`, then `pico-cli app launch com.replaycourt.clockcat`
2. The app asks once for room data to find your floor. Both answers work. A golden wheel turns while it looks for the floor (up to about six seconds), then the table appears.
3. Take the clockwork out of the cat: point at it, pinch, pull it out, let go.
4. Carry parts from the tray to the clockwork the same way. **Hint** (on the wood beside the cat) shows a part, pressed again its place.
5. Short on time? **Skip** finishes the repair for you. Then wind the key (circle, or simply hold it) and put the clockwork back into her.
6. Drag the clockwork to see its engraved back. Stroke the cat when she is awake.

No account, no network, no sign-in.

## Good to know

- The app asks once for room data to find your floor, so that the table can stand on it. It has no network permission; nothing leaves the device.
- Tested in the PICO Emulator.
- The app itself: all rights reserved. Third-party parts are listed in [NOTICE.md](NOTICE.md); the Apache licence text here is only for the parts named there.
