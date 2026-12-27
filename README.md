# Breeze Studio

Breeze on your PC: one window, with a tab for each kind of work. It talks to Breeze on a Switch over
Wi-Fi, to a game in an emulator (the Lichii fork, or any yuzu-family emulator through emuhost), or to
a game running on the PC itself through pchost.

**New here? Start with the [Breeze Guide](https://tomvita.github.io/Breeze-Guide/)**: installing the tools, using cheats and making your
first cheat, step by step. Questions and problems: [report them there](https://tomvita.github.io/Breeze-Guide/report.html).

This repository holds Studio's releases. Breeze itself is released on
[Breeze-Beta](https://github.com/tomvita/Breeze-Beta/releases); each Breeze release note names the
Studio release to use with it, and each Studio release names the Breeze it needs.

## First time

1. Install **Python 3** from [python.org](https://www.python.org/downloads/) (on Windows keep "py launcher"
   ticked; it is on by default).
2. Download `pc_app.zip` from the [latest release](https://github.com/tomvita/Breeze-Studio/releases/latest)
   and unzip it into a folder of its own.
3. Double-click `breeze_studio.bat` (or run `python breeze_studio.py`). The first time, Studio says which
   Python packages are missing (Pillow, capstone) and installs them if you say Yes.
4. Start what Studio talks to, then type its address and code at the top and press **Connect**:

| You use Studio with | First | Address | Code |
|---|---|---|---|
| a Switch | open Breeze, turn on Settings > PC connect (same network as the PC) | the IP Breeze shows | the code Breeze shows |
| the Lichii fork from tomvita | Configure > Debug > Enable PC connect, start a game | `127.0.0.1` | the code shown there |
| another yuzu-family emulator including Lichii | turn on Enable GDB stub in its Debug settings, start the game, then `emuhost.exe` (`emuhost_<version>.zip`) | `127.0.0.1` | `1234` |
| a game on this PC (64-bit Windows; the game may be 32-bit) | start the game, then `pchost.exe` (`pchost_<version>.zip`) | `127.0.0.1` | `1234` |

The address and code are remembered. If Connect fails, the Start page says what to check:
"nothing answers" means nothing is listening yet (step 4's "First" column), "no answer" means the IP or
the network is wrong, and a wrong code says where the right one is shown. For a Switch, **System...** then
appears next to Connect: HOME, Reboot and more through sys-ftp, without Breeze running.

## Downloads

Each [release](https://github.com/tomvita/Breeze-Studio/releases) has:

- **`pc_app.zip`**: Breeze Studio and the PC app (`breeze_studio.py`, `pcconnect_app.py` and the
  `studio` folder). Unzip it into one folder, keeping `studio` beside `breeze_studio.py`.
- **`emuhost_<version>.zip`**: `emuhost.exe`, for a game in an unchanged emulator of the yuzu family
  (from 0.6, released here; 0.5 was in Breeze beta129.04). Turn on the emulator's GDB stub, start the
  game, then emuhost; connect Studio to 127.0.0.1, code 1234.
- **`pchost_<version>.zip`**: `pchost.exe`, for games on the PC (64-bit Windows; from 0.9p
  the game may be 32-bit). Start the game,
  then pchost; connect Studio to 127.0.0.1, code 1234. From 0.7 it holds `breeze_mono.dll` too
  (Unity Mono games): keep it beside `pchost.exe`.

A release whose notes say "added" also got a newer emuhost or pchost after it came out.

## Cheats on a Switch emulator

1. Download `emuhost_<version>.zip` from the [latest release](https://github.com/tomvita/Breeze-Studio/releases/latest)
   and unzip it.
2. In the emulator's settings, Debug: turn on **Enable GDB stub**.
3. Start the game, then `emuhost.exe`. It prints the cheat file's path, for example
   `...\atmosphere\contents\<title id>\cheats\<build id>.txt`.
4. Put your cheat file there, with that name.
5. Tick the cheats you want in emuhost's cheat window (from 0.7; **Ctrl+Alt+C** shows or hides it), or
   start Breeze Studio, connect to `127.0.0.1`, code `1234`, and double-click one in the **Cheats** tab.
6. On the controller, **Minus+Plus** pauses the game and opens the cheat list over it (the pad menu):
   Up / Down, **A** to switch a cheat, **B** back to the game.

Keep emuhost open while you play; you can close Studio. Quit emuhost with Ctrl+C.

## Cheats on a PC game

1. Download `pchost_<version>.zip` from the [latest release](https://github.com/tomvita/Breeze-Studio/releases/latest)
   and unzip it.
2. Start the game, then `pchost.exe`, and type the number of the game in its list.
3. Put your cheat file in the folder pchost prints (the cheat window's **Open cheat folder** opens it).
4. Tick the cheats you want in pchost's cheat window. **Ctrl+Alt+C** shows or hides it.
5. On an XInput controller, **Select+Start** pauses the game and opens the cheat list over it (the pad
   menu, from 0.9): Up / Down, **A** to switch a cheat, **B** back to the game. Use a borderless or
   windowed game: nothing shows over exclusive fullscreen.

Studio is not needed for this. Keep pchost open while you play; quit it with Ctrl+C.

More in the guide: [Playing with cheats on an emulator or a PC game](https://github.com/tomvita/Breeze-Beta/blob/master/docs/breeze%20studio.md#playing-with-cheats-on-an-emulator-or-a-pc-game).

## What you need

- **Python 3** with Tk (the python.org installer for Windows includes it; on Linux `python3-tk`).
- `pip install pillow capstone`, and `keystone-engine` for Hook here in the Code tab.
- For a Switch: Breeze with PC connect on (Settings > PC connect shows the address and the code).

## Guide

The [Breeze Studio guide](https://github.com/tomvita/Breeze-Beta/blob/master/docs/breeze%20studio.md)
and [PC Connect](https://github.com/tomvita/Breeze-Beta/blob/master/docs/pcconnect.md) (emuhost,
pchost) are in Breeze-Beta's docs.

Feedback and support: [Discord](https://discord.gg/bEFfp7MZUD).
