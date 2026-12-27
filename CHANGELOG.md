# Changelog

## [0.33] - 2026-12-27

Use with Breeze **beta129.14** (needed for typing into Breeze's keyboard), **emuhost 0.7m** for an emulator and **pchost 0.9p** for games on the PC (both as with 0.32, attached here again).

- **Screen: type straight into Breeze's keyboard.** When Breeze opens its keyboard, just type, as if a USB keyboard were plugged into the Switch: Enter is OK, Esc is Cancel, and Left, Right, Home, End, Backspace and Delete edit. The line at the bottom is for pasting now: click it or press **Tab**, and Enter sends the whole line. With an older Breeze it works as before.
- **Screen: the picture keeps its size** when that line appears. The window grows to make room and shrinks back after (not when it is maximized or as tall as the screen).
- **Screen: fixed, the picture jumped back for a moment** after a key press with **Game input** off. The Switch itself was right; Studio showed a picture taken before the key press after a newer one.
- **System... when Connect to a Switch fails.** The button next to Connect reaches the console through sys-ftp, so it works while Breeze is not running: HOME, how full the memory is, Terminate, Reboot and Shut down.

Details in the [guide](https://github.com/tomvita/Breeze-Beta/blob/master/docs/breeze%20studio.md) and in [PC connect app](https://github.com/tomvita/Breeze-Beta/blob/master/docs/pc%20connect%20app.md).

Tried on a Switch: typing, System..., and that no old picture is shown after a command. Tried only in a test window: the window growing.

## [0.32] - 2026-12-26

Use with Breeze **beta129.13**, **emuhost 0.7m** for an emulator and **pchost 0.9p** for games on the PC (both as with 0.31, attached here again).

- **Search: measure a pie.** Some icons fill like the hand of a clock, for example a skill's cooldown. In **Compare with now, measure a bar or a pie...** pick **pie** and drag a box that just fits the round or square icon: Studio tells how full it is in both pictures, and **Use in Roughly** puts that into the search. It starts at 12 o'clock and goes clockwise; drag the blue line when it starts elsewhere.
- **Search: old files are deleted by themselves.** A candidate file holds addresses of one run of the game and is of no use after a restart. Studio now notices that the game was started again, and deletes the search files of earlier runs, with their steps and pictures. The status line says how many and how large they were. Files that a search did not make stay.
- **Fixed: a working pointer chain shown as broken.** A chain through memory that the game allocated after Studio connected stopped halfway in the Memory tab and in a cheat's What it does.
- **Moving cheats:** where there is no copy of the game's code yet, Studio names the new button in Breeze: **Game Information > Prepare update kit**.
- The [guide](https://github.com/tomvita/Breeze-Beta/blob/master/docs/breeze%20studio.md) was checked line by line against the program, and corrected.

Tried with made pictures of pies and with stand-in files. Not tried yet: a pie in a real game.

## [0.31] - 2026-12-25

Use with Breeze **beta129.12**, **emuhost 0.7m** for an emulator (both the same as with 0.30, emuhost re-attached here) and **pchost 0.9p** for games on the PC (new, needed for 32-bit games).

- **32-bit PC games.** pchost now attaches to a 32-bit program as well (its list marks one "(32-bit)"), and Studio follows by itself: search, pointer scan, pointer cheats, watches, breakpoints, the Code tab and AOB code cheats. Pointers are 4 bytes and registers are `eax` to `edi`.
- **Make AOB hook on a 32-bit game** turns the whole addresses in the game's code, which change at each start, into wildcards in the pattern, and warns when an instruction you replace has one.

Limits on a 32-bit game: it has no list of its functions, so Studio finds them by the calls to them and a few can be missing. The Unity and Unreal object views, the Mono maps and the `ptr` / `~ptr` search conditions are for 64-bit games. Windows itself must still be 64-bit.

Tried on BioShock Remastered: a pointer scan, data watches, breakpoints and stepping, pointer cheats, and a moon jump made with an AOB hook. No other 32-bit game was tried yet.

## [0.30] - 2026-12-25

Use with Breeze **beta129.12**, **emuhost 0.7m** for an emulator and **pchost 0.9o** for games on the PC (all three are new; only Roughly needs them).

- **Search: every step is kept.** Beside the candidates, a **Steps** list shows each step of the target with its condition, how many it left, the time and a **picture of the game** at that moment. Pick a step to see its candidates; **Undo** goes back one step at a time.
- **Search: Split.** All HP were 100, now some are 50 and others 45: split off each group as a target of its own, and the step stays as it is. **Split by type** does it for `==*A` and `==**A`, one target each for u32, f32 and f64.
- **Search: Use as B** puts any kept step in `SAMEB`, `DIFFB`, `B++`, `B--` or `NotAB`: `hp:1` is step 1 of `hp`. The steps in use are marked yellow.
- **Search: Roughly and RoughlyB**, for a bar without a number. "It is about halved" is `50` (it takes 40 to 60) or a range, `45-55`: 100 -> 50 stays, 100 -> 1 and 100 -> 99 go, which `--` keeps. RoughlyB compares with a B step, so with B made at a full bar you type what the bar shows.
- **Search: compare the screen and measure a bar.** Under the picture, **Compare with now, measure a bar...** shows a step's picture beside the game as it is now, with zoom and **only what changed**. Drag a box over a bar and it tells how full the bar is in both; **Use in Roughly** puts that into the next step. It works on bars that fill right, left, up or down. Check the yellow line on a shiny or patterned bar, and compare an XP bar within one level.

Kept steps take 16 bytes a candidate on the SD card; the list's title shows the total, and right-click deletes a step's file. Pictures stay on this PC.

Tried with a Switch game in Lichii and with a test program in pchost. Not tried yet: emuhost 0.7m with an emulator (it builds), Studio 0.30 with a real Switch, and a search step from a measured bar in a real game.

## [0.29] - 2026-12-24

Use with Breeze **beta129.11**, **emuhost 0.7l** for an emulator and **pchost 0.9n** for games on the PC (all three are new).

- **Search: the next step is type and Enter.** A target's row starts with the condition that made its file, so for the usual second search you type the new value and press **Enter**. Enter works in New target too. **Step all** steps only the rows whose value is typed (or whose mode you picked).
- **Search: `==*A` and `==**A` are second and third in the list, and say what they found.** They look for A as u32, f32 and f64 at once, so these targets no longer read `u32`: a new **type** column gives each candidate's type, and Set, Inc, Revert, Hold, Bookmark and the batch buttons write in it. Before, a float of 100 showed as 1120403456. When they find nothing, Studio reminds you to try `u16`, then `u8`, which they leave out.
- **Search: a target can change its data type** from the next step on, with the box on its row.
- **Files: sort and View.** The newest file is first; click Name, Modified or Size to sort. **View (F3)** or a double-click shows a text file from either side. The times of a Switch's files need Breeze beta129.11.
- **Build saved:** Studio keeps a copy on this PC of the code, maps and cheats of every game build that has cheats, because moving cheats after an update needs the old build. The strip's right end shows it, and turns it off.
- **Essentials file (prototype):** a small file per game with what is needed to find its cheats again after an update, to share instead of the whole build. Switch games only, Unity best; needs numpy.
- **Cheats that can't run are named** instead of silently stopping the ones after them, in emuhost and pchost too.
- **Unity maps of another game version are refused** in the Objects tab.
- The window no longer jumps by a few pixels every 3 seconds.

Not tried yet: emuhost 0.7l with an emulator (it builds, and its core passes its tests), and Studio 0.29 with a real Switch.

## [0.28] - 2026-12-22

Use with Breeze **beta129.10**, **emuhost 0.7k** for an emulator and **pchost 0.9m** for games on the PC (all three the same as in 0.27, re-attached here).

- **Merge read + write takes several reads and writes their sum.** Pick the write and every read (ctrl-click): `the_health = the_max_health + the_max_health_add`. Studio asks whether to add them as floating point (float / double: a GameMaker real, a Unity float) or as integers. Each extra read gets a register no picked cheat uses, and a read that shares the write's chain still walks it once. On The Slormancer the hero's full health is the_max_health (566) + the_max_health_add (104) = 670, which the merged cheat computes.
- Float math needs a cheat VM that has it: Breeze's dmnt, Lichii, emuhost and pchost do; Eden's does not.
- **What it does reads float math:** `98AEE0D0` shows as `R14 = R14 +f R13` with the sum.

## [0.27] - 2026-12-22

Use with Breeze **beta129.10**, **emuhost 0.7k** for an emulator and **pchost 0.9m** for games on the PC (all three the same as in 0.26, re-attached here).

- **GameMaker games (YYC) in the Objects tab.** Every object's instances with their variables by name, typed by what they hold (real, int, bool, string, array, struct), arrays opened as rows, values edited in place, and a chain to each. Tried on The Slormancer in Lichii.
- **GameMaker: Make anchor.** An instance has no pointer from main, so its chains broke with every room. Right-click a variable > *Make anchor: this object from main* hooks one of the object's per-frame events to park the instance at a free slot after main's data, and adds a clear cheat that is kept last; from then on the object's chains, and Make cheat, start at `[main+slot]`, and a cheat through it writes only while that instance exists.
- **GameMaker names elsewhere:** Search candidates are labelled `obj_hero_mage.the_mana`, `global.gold`; the Memory tab names variables and maps on its page; the Watch and Code tabs name GML functions (`gml_Object_obj_hero_mage_Draw_64`) and the instruction watch's "what it is" column names the instance; the Cheats tab's What it does names each hop and the variable written.
- **Cheats: Change to read and Merge read + write.** Right-click a cheat's store line > *Change to read* makes it load that place into its register instead. Pick that cheat and a write (ctrl-click) and press *Merge read + write* under the list: one new cheat, off, that writes the one field with the other (`the_health = the_max_health`), walking the chain they share once.
- **Links between tabs move to the other tab only when it can show the place.** When it cannot (an address that is not readable, a value that is no variable), Studio beeps and says why in red above the tabs, and stays where you were.
- **Watch: several data watches tell their rows apart:** an address column, a *show* box (the newest watch, all watches, or one), older rows in grey.
- Set the cap / Make cheats (attributes) are greyed out on rows that are not Unreal GAS attributes (choosing them there did nothing).

## [0.26] - 2026-12-20

Use with Breeze **beta129.10** (new: PC connect stays fast with Studio connected to a Switch), **emuhost 0.7k** for an emulator and **pchost 0.9m** for games on the PC (both the same as in 0.25, re-attached here).

- **Studio on a Switch is fast with Breeze beta129.10.** With Studio connected, a long reply from Breeze could take minutes (Edit source on a hook cheat about 3.5 minutes, `maps` up to 123 s); with beta129.10 Edit source opens in 3 s and memory reads are as fast as with no Studio. Nothing to change in Studio: update Breeze.
- **Screen tab: the screen is captured only while it is shown.** It captured whenever Studio's window was in front, whichever tab was shown, so the Switch kept making about 15 pictures a second nobody saw. Now it captures while the Screen tab is shown or is a window of its own, and while recording; switching back resumes it at once.

## [0.25] - 2026-12-19

Use with Breeze **beta129.09** (new: two cheat update fixes), **emuhost 0.7k** for an emulator and **pchost 0.9m** for games on the PC (both the same as in 0.24, re-attached here).

- **Off values in every Make cheat.** The Make cheat dialogs of Objects, Memory, Pointers and Bookmarks share one row: "When turned off, write:" with the value read now, a tick to leave it out and Edit... to change it. A "= Field" value leaves it out by itself.
- **Cheats tab: an Off line.** The picked cheat's off value, with Add off value..., Change... and Remove. Add reads the current value at the cheat's last store. The What it does lines name the off block.
- **Objects: pick fields to show on a row, as Breeze's field view.** Extract: pick fields... starts a session from any object of a chain; Space or the menu picks a field, also several levels down, and with "also on the objects in between" every level of the chain shows it. A `*` marks a field shown in some type's rows; a click on the `*` removes it everywhere.
- **Objects: a chain bar from main.** Under the title, `main+8B1C370 > _playerStats > ...`: each part opens its object with the cursor on the field the chain goes on through; right-click for Memory and Copy chain.
- **Objects: the what column explains itself.** Hover over the shown values to see each one with the fields it is read through; double-click one to open its object on that field; right-click one for Make cheat of that value. With several rows picked, Make cheat makes one for each: edit the first, the others follow (the row's word in the name changes, each keeps its own off value).
- **Objects: Back and Forward keep the row.** The picked row is picked again and scrolled into view (it was scrolled just out of sight).
- **Objects (Unity): a struct's fields show their offset from the object**, with a sub offset, as Unreal does.
- **Cheats: Cut (-) / Paste (+) stack** as on Breeze's Cheats screen; a 5-type load's form 3 reads as `[region+S+A]`, as the cheat VM does.
- **Edit source** rebuilds a Hook here script from an ARM hook cheat's words when it has no saved source.
- **Code: the register panel has a right-click menu** on its addresses (Open in Memory, Follow pointer, Go to code, change, copy); a double-click edits the value in the multi-type pop-up.
- **Files: Take screenshot (F12)** saves the game's screen as a 720p JPEG in the PC panel's folder.
- Game folders are named as Breeze names them (":" dropped, not "_"). After a lost connection the tabs connect again (field names had gone blank).

## [0.24] - 2026-12-16

Use with Breeze **beta129.08** (new: the Unreal profile scan fix below), **emuhost 0.7k** for an emulator (new) and **pchost 0.9m** for games on the PC (new: `pchost.exe`; `breeze_mono.dll` is the same as in 0.8c, keep them side by side).

- **Objects (Unreal): a profile with the wrong name offset still opens.** The Unreal profile scan could store the wrong place for an object's name (`UObject.NamePrivate`), where every object reads "None", and the Objects tab then stopped with "GWorld holds no World object now". Studio now checks the offset on the World class and tries the usual ones when it does not read "World". On The Invincible (UE4, in Lichii) the profile said +0x2C; Studio uses +0x18 and lists 105,853 objects of 3,279 classes.
- **The scan itself is fixed** in pchost 0.9m, emuhost 0.7k, Lichii and Breeze beta129.08: a name index 0 counts as "None" whatever number follows it, so that offset no longer wins. In Lichii at the game's main menu, the scan before the fix wrote +0x2C and the fixed one +0x18.

## [0.23] - 2026-12-16

Use with Breeze **beta129.07** (new: a Switch's Cheats screen and PC connect `cheats off` write a cheat's off value too; with an older Breeze only Studio's own Off does), **emuhost 0.7j** for an emulator (new) and **pchost 0.9l** for games on the PC (new: `pchost.exe`; `breeze_mono.dll` is the same as in 0.8c, keep them side by side).

- **Make cheat: Off value.** A cheat that sets a value (a speed, a multiplier) left the game holding it after it was turned off. The Make cheat box (Objects, right-click a value) now has an **Off value**, filled in with the value read now (the game's own); clear it for none. Turning the cheat off writes it once, at the place the chain reaches then. It goes in the cheat as a block that never runs (`C046E5E0` ... `20000000`), so other cheat tools skip it. A copy cheat (`= Field`) starts with none.
  - Studio's **Off** and **Turn off all** write it, and so do Breeze beta129.07, Lichii, emuhost 0.7j and pchost 0.9l when the cheat goes off any other way.
  - On Eclipse: Edge of Light (in Lichii): Move speed x2 holds 3.0; turned off, the game's 1.5 is back.
- **PC connect `cheats off` puts code patches back** in emuhost 0.7j and pchost 0.9l (and Lichii, Breeze beta129.07): turning a code-patch cheat off with `cheats state <id>:off` used to leave the patch in the game; only Studio's Off and Breeze's second press put the instruction back.
- **Objects: PlayMaker FSMs (Unity).** A game built with PlayMaker (state machines instead of C# code) keeps many values in the machines' variables. The **PlayMaker FSMs** button lists the shared variables and each machine running now with its active state and variables (`float speed`, `bool inRecallZone`), with live values and a chain for Make cheat. On Eclipse: 76 machines and 73 variables.
- **pchost 0.9k: a game whose window has no title** is in the program list as "(no title)" (Wartales).

## [0.22] - 2026-12-15

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.7i** for an emulator (new) and **pchost 0.9j** for games on the PC (new: `pchost.exe`; `breeze_mono.dll` is the same as in 0.8c, keep them side by side).

- **Pad menu: the cheats from the controller (pchost 0.9j, emuhost 0.7i).** **Select+Start** (Minus+Plus on a Switch pad, and in emuhost), held by themselves, pauses the game and shows the cheat list over it, large and on top, while the game keeps the focus:
  - Up / Down (or the left stick) move, LB / RB (L / R) a page, **A** switches the cheat, **X** turns them all off, **B** or the combo again goes back to the game.
  - The game goes on only once every button is let go, so the button that closed the menu does not reach it, and the cheat window is hidden again.
  - The combo opens the menu only when nothing else is held, so a game move that holds more buttons opens nothing, and an emulator's L / R + Plus + Minus hotkeys stay its own.
  - The window's **Pad menu:** button sets another combo: click it, press any button, then hold the combo until two seconds run out. It is kept in `pad_menu.txt` beside the exe.
  - It needs a borderless or windowed game: nothing shows over exclusive fullscreen. pchost reads XInput pads; emuhost reads the game's own input memory, so any controller the emulator takes works.
- **emuhost has the cheat window too (0.7):** a check box per cheat, **Ctrl+Alt+C** to show or hide it, so cheats can be played without Studio.
- **Toggle keys on a pad are Select + a button**, written `Pad Select+Up` (was `Pad Back+`; the old name is still read).
- **Icons of their own:** Studio (blue) no longer shows Python's icon in the taskbar, and pchost (green) and emuhost (purple) have theirs built in; `breeze_studio.ico` is for a shortcut.
- **pchost 0.8f: several AOB cheats in a big exe.** Windows hands out memory 64 KB at a time, and Black Myth: Wukong has a single free place near its code: the first hook took it and the other cheats could not go in. The caves now share one 64 KB pool. **Make AOB hook** keeps what you typed when a pattern search ends late.
- **pchost 0.8e: Unreal maps of a protected exe** whose code is mapped read-write-execute (Black Myth: Wukong): no object passed the map's checks before, and a DLL's object was taken for GWorld.
- **pchost 0.8d: a read/write watch shows a write that leaves the same value as W** (it showed R).
- **Unreal Find chain follows 64 holders a level** (was 16) with the host's pointer index: Guns of Eschaton's save object, with about 100 holders, had no chain before.
- **Unreal Field view finds array items:** an address inside a TArray or TMap builds the pointer index (about 17 s on a 13 GB game) instead of a 30 s scan that found the array by luck. Search names the field (`BP_Inventory_C.AllItems[21].Amount`, was `+? in AllItems`), and so does Memory once the array was found.
- **The cheat window** sizes itself when the game has no cheats yet too, and has a **Pad menu:** button.

## [0.21] - 2026-12-13

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.6a** for an emulator (the same as in 0.20) and **pchost 0.8c** for games on the PC (new).

- **Studio says so when another Studio is already open (Windows).** Starting a second one lists the open windows, with the host and game each is on:
  - **Switch to it** brings the picked one to the front.
  - **Close it and open here** closes it, then opens the new one.
  - **Open another** keeps both, for a Switch and a PC game at once.
  - `python breeze_studio.py --new` opens another without asking.
- **Closing Studio ends its process when it was started without a console (`pythonw`).** Before, it could keep running with no window, still connected to the game.
- **pchost 0.8c: roots on a game with no cheats yet.** Saving a root (a pointer base that is found again every run) failed with "cannot write" until the game had a saved cheat. The game's cheats folder is now made first.
- **Remote control:** each open Studio gets its own port (6810 to 6819). `studio_remote.py studios` lists them, `--game <words of the title>` or `--port <n>` picks one, and with several open it asks which instead of using the first.

## [0.20] - 2026-12-12

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.6a** for an emulator and **pchost 0.8b** for games on the PC (both the same as in 0.19).

- **Memory: several tandems at once.** **Open in tandem** now adds a view beside those already open instead of replacing the one there, so you can compare three or more records side by side.
  - A value that differs from the first view's is marked red, and each tandem counts its own.
  - **move together** is set per tandem: one with it off stays where it is while the others follow a pointer, ◀ / ▶ or Back with you.
  - **✕** closes one tandem. **Closed tandems ▾** opens it again, also the next time you play (the last 25 of each game build are kept).
  - **insert next to original** puts a new tandem right after the view it was opened from, instead of at the end.
- **Hook here (ASM cheats on a Switch or an emulator): more room for code caves.**
  - When main's code has no room, the cave goes in the free end of another code module in reach (sdk, subsdk), and last in the one below main. A cave in sdk or subsdk has not been run in a game yet: if such a cheat does not work, tell us, and use `cave_start` to place it elsewhere.
  - Gaps between the other cheats' caves are filled first, and a deleted cheat's space can be used again without restarting the game. The exceptions wait for a restart: its hook still jumps there, its code calls a game function, or Studio cannot tell what the code left there is.
  - **`cave_start = 0x1234`** on a line of the script puts the cave at that address, as in Breeze. Studio warns when another cheat writes there too, or when it is over the game's own code.
  - Where the free space starts is shared with Breeze (`cave_floor.txt` in the game's folder).
- **Two cheats no longer get the same cave.** It happened when you pressed **Add cheat** twice, or had two Hook here windows open.
- **Cheats tab: Delete puts the game's instruction back** for an ASM cheat made with Hook here. Before, a cheat deleted while it was on kept running until the game restarted.

## [0.19] - 2026-12-11

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.6a** for an emulator and **pchost 0.8b** for games on the PC (both the same as in 0.18).

- **Objects (Unreal): offsets from the object, and a sub offset column.**
  - **offset** is now always counted from the object's start, the same number the Memory tab gives. In Professor Layton and the New World of Steam, `TotalPoint` is `+238` in `SaveGameUserData`. Before, a field inside a struct showed its offset in that struct (`+0`).
  - The new **sub offset** column breaks it down one struct at a time: `+80+1B0+8+0` is `SaveUserData` at +80, `SaveDataBasicData` at +1B0 in it, `BasicParam` at +8, then `TotalPoint`. It shows when a row is inside a struct.
  - Structs inside structs unfold in place up to 6 levels deep (it was 2). Only a struct of more than 120 fields opens on its own, and that view keeps both offsets and names the object it is in.
- **Find chain on a value inside a struct (Unreal).** Find chain finds the chains to the object that holds the value, then adds the value's offset. In Professor Layton, `TotalPoint` came out as `OwningGameInstance > m_GameManagerInstanceList > [+50] > m_CurrentSaveGameUserData > SaveUserData.SaveDataBasicData.BasicParam.TotalPoint`. Before, in a struct opened on its own, it said "pick a row that points at an object".
- **Objects no longer stops responding after an Unreal Find chain on a value.** Saving the result page failed, and from then on Back, From the player and every new view did nothing until Studio was restarted. It also left the saved Find chain pages (`studio/views/<TID>.results.json`) cut short. The page is now saved whole, and an error in a view shows in the status line instead of stopping the tab.
- **Field view right after Studio starts (Unreal).** Sent before the class list was read (Bookmarks > Field view at once), it failed. It now waits for the list, and the status line counts the seconds.
- **Export a list to a text file.** Right-click in Objects, Results, Memory, Search's candidates, Pointers, Instances, a Bookmarks group or a Watch page > **Export ... to a text file**. It writes the title and the rows shown, columns lined up, to a `.txt` file you pick (`studio/views/exports` by default).
- **Remote control:** `stacks` shows where each of Studio's threads is; `send <tab> <method> [args]` does what a tab's link menu does.

## [0.18] - 2026-12-11

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.6a** for an emulator and **pchost 0.8b** for games on the PC (both the same as in 0.17).

- **Memory: tandem mode, two records side by side.** Right-click a row > **Open in tandem** (or **Open what it points at in tandem**), or **Tandem...** on the bar, opens a second view beside the first. Every tab's address menu has **Open in tandem** too, and so does the Code tab's instruction watch. Each view shows the same range of its own record, with the first view's rows and types, so each row has its pair beside it. A value that differs is marked red in both views, the tandem's bar counts them (`5 of 14 values differ`), and **Next difference** steps through them. Pages, scrolling and the picked row move together. With **move together** on, following a pointer and ◀ / ▶ do the same in both views, so two objects of a class can be walked step by step.
- **Names for native Switch games.** Code > More > **Names from RTTI** names a game that keeps no symbols, from its C++ RTTI: each virtual function becomes `Class::vfN`, and each class gets a line in `object_names.txt`. It writes `native_function_map.txt`, which the Code, Memory and Watch tabs read. DK Bananza: 3,959 Havok / nn functions and 779 classes in 1.2 s. Right-click > **Name this function...** adds a name by hand. Hand names win over made ones and are kept when the RTTI names are made again.
- **`object_names.txt` takes `class M+<vtable> Name` lines,** for games with no names in memory (DQM The Withered World): a type pointer is named outright, relative to main, so it holds across runs. Memory's names and field labels then attach to those objects.
- **Hook here (ASM cheats):**
  - When main's code has no room left at its end, the cave goes in the free tail of the module just below main (written as Breeze's Add ASM does, shown as `M-3D30`). DQM The Withered World has only 0x80 free bytes there; 18 of its cheats were made this way.
  - **Off** (and Turn off all) puts the game's instruction back for any Hook here cheat. Before, only the code-patch block form got it back, and other hook cheats kept running their cave after Off.
  - **Edit source > Replace** keeps a cheat's key condition and its block form. **Add as new** adds the edited script as a new cheat in a fresh cave, and leaves the old one as it was.
  - `adr xN, <number>` (and to a `name = value` constant) is assembled right. Keystone gets it wrong at any base.
  - **Edit source** on a code-patch block cheat opens its patches as instructions. **Replace** keeps the cheat's id, key and other lines, and puts the game's word back where a patch was dropped.
- **AOB hooks on PC games:**
  - **Check** finds a cheat's own hook while it is on, instead of saying the pattern is not in the game's code.
  - **Check** refuses a cave that leaves the stack moved differently from the bytes it replaced, and names the instruction to keep. A hook that swallowed an `add rsp, 0x28` crashed Serious Sam Fusion.
  - **Edit source** no longer opens an older source left under the cheat's name.
- **Unreal:** UE 5.6 arrays open (the inventory of The Adventures of Elliot was `TArray<?>`). Memory names array elements (`Items[12].Num`) and an FName field's text. The fields of a struct too big to unfold are named in Search, Memory and Field view.
- **Watch:**
  - After a game restart the code under a row is read at main's new base.
  - **Called from** skips a return address inside the function itself.
  - **Clear** works on a PC game.
- **Remote control:** `rows` reads the Code window's listing; `select` picks several rows, or a row by a name with spaces.

### Updated on Dec 11

`pc_app.zip` replaced: with **move together** on, **Back** (and the mouse's back and forward buttons) in Memory's tandem mode now moves both views. Before, it moved only one, and the two then showed different records.

## [0.17] - 2026-12-03

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.6a** for an emulator (the same as in 0.16) and **pchost 0.8b** for games on the PC (new: `pchost.exe`; `breeze_mono.dll` is the same as in 0.8a, keep them side by side). Held keys on AOB cheats and the XMM registers need pchost 0.8b.

- **Hold-to-use code cheats on PC games.** **Condition key...** in the Cheats tab now works on an AOB code cheat (pchost 0.8b). The hook goes in once when the cheat is turned on; after that its jump is in the game's code only while every button of the key is held (XInput pad), and the game's own bytes are back the rest of the time, reusing the same cave. In Dawn of War IV, holding L+R put the jump in and took it out three times on the same cave. **What it does** names the key and whether it is held now. The key is one more word after the last block (`80000080` = R), documented in pchost's README.
- **pchost no longer freezes from a click in its window.** A click in pchost's console started a text selection, and Windows holds every line a program prints while one is open. The cheat thread waited inside that print while holding the cheat engine's lock, so the cheat window and every `cheats` command waited too, until Esc. pchost 0.8b turns QuickEdit off; right-click > Mark still selects.
- **Unsaved cheats are no longer lost when a key is set.** pchost reloaded every cheat from the SD whenever any of its files changed, so **Auto keys** (which writes `hotkeys.txt`) dropped the cheats added but not yet saved. Now `hotkeys.txt` reloads only the keys, the roots files only the roots, and only the cheat file or `toggles.txt` reload the cheats.
- **Find chain goes through dictionaries and nested arrays** (IL2CPP):
  - The function map writes a dictionary's generic arguments without `*`, so Find chain followed no `Dictionary` of objects. It also rated every class with a dictionary field as two steps from the target, and its level-by-level walk spent its 40,000-object budget before reaching the target. It now walks best-first. Dawn of War IV's requisition (`Battle > _resourceSystem > Dictionary > Dictionary > Balance`) is found in 0.1 s, where before nothing was found.
  - A value in an array held by another array (an ECS table's `_storages`) is climbed up to 3 arrays to the object that owns it.
  - A failed search says so on its Results page, instead of "Finding chains to..." for ever.
- **Instances on a struct class** (a value type, such as an ECS component: Dawn of War IV's `Health`) lists the values in its arrays, one row per element that is not all zero, with the same columns and **where** filter. Both Instances views find objects through the host's pointer index: Health went from 55 s to 18 s, Unit from 37 s to 19 s.
- **Memory:**
  - A `List`1` shows its fields; before, only klass and monitor showed (the map's open generic has every field at +0, so the class is now read from the object itself).
  - A `String` shows its whole text.
  - The address box no longer overwrites what is being typed.
  - **Make cheat** shows a float value as a float.
- **Code:**
  - **Bookmarks:** Ctrl+B (or right-click > **Bookmark this line**) shades a line and keeps it for this build. **Bookmarks...** lists them to jump back to.
  - At a break on a PC game, **Float** shows the XMM registers (`v0` to `v15`, `v0` being `xmm0`), read with pchost's new `held v`.

## [0.16] - 2026-12-01

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.6a** for an emulator and **pchost 0.8a** for games on the PC (both the same as in 0.15).

- **RE Engine games (Capcom) in Objects.** Studio reads the game's own type database (version 78, Mega Man Star Force Legacy Collection): **Build map** reads the main module (about 220 MB, about 30 s on an emulator) and writes `re_field_map.txt` and `re_function_map.txt` to the game's folder; nothing new is needed on the console or the host, only a host that reads memory in bulk (an emulator, pchost). Then it works as the Unity view does: the class list, **with statics**, objects by pointer, arrays and lists, **has field**, **Find chain**, **Make cheat**, **Instances**, **Methods** and the Code tab's names. Statics sit at fixed places in main, so their cheats need no root. On Star Force 3 Find chain to the money (`app.rr3.Define.ZENNY_WORK`) took 2.1 s: `GAElement`1._Instance > Ex_cItemBag > mZennyMgr > mpWork`. Memory, Search and the Cheats tab's **What it does** name RE fields too.
- **Memory names functions** for addresses in main's code, on every engine.
- **Objects: the player's objects are marked (Unreal).** A class view walks three levels of object fields out from the player's pawn and controller (0.05 s on Trakonius), tags the player's object (`player: Pawn.CharacterRegistry`), lists it first and gives it the chain from main, so Open > field > **Make cheat** gets a full chain. **From the player** opens that route.
- **has field keeps the objects.** A "has field" search on a class view hid every object row, leaving only the layout's row, which has nothing to open. The objects stay now, each showing the value of the field found (`Health=7FED727788C0 ...`).
- **Cheats tab:**
  - **Merge into** works on plain cheats too (no code patches): the picked cheat's code is added to the end of the named cheat, in one key block when both use the same key, and the picked one is removed.
  - The code box shows a cheat's new code after a refresh when it changed elsewhere (an edit over PC connect, an id used again after a delete), unless it holds an edit you have not applied.
  - The list is read as soon as the tab is shown, so a cheat made in Objects or Memory is there at once.
  - The **Add as new** box now reads **new one on** (it never turned the picked cheat on).
  - The cheat summary counts only 8-byte reads as pointer hops.
- **Remote control** (127.0.0.1:6810, for scripts and AI helpers): an action that opens a dialog no longer stops Studio until the dialog is closed by hand; the reply names the dialog so `set`/`click` can answer it, and Windows message boxes are answered with the new `boxes` and `answer yes|no|ok|cancel`. `rows` lists rows past the first 60.

## [0.15] - 2026-12-01

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.6a** for an emulator (the same as in 0.14) and **pchost 0.8a** for games on the PC (new: `pchost.exe` and `breeze_mono.dll`, keep them side by side). Enum names on a Unity Mono game need pchost 0.8a; with an older pchost those fields show numbers, as before.

- **Enum values by name.** A field whose type is an enum shows its name beside the number: `currentControllerState  4 (Jumping)`, flags as `A|B` (`DeviceFlags  4560 (Native|DisabledInRuntime|...)`). **Edit value** on such a field opens the names in a list you can filter (type `jum`, Enter), or takes a number; **Make cheat** has a **Names...** button for its value. A field is read at its enum's own size: Sulfur's `EntityAttributes` is 2 bytes, read as 4 before.
  - **Unity Mono games** (pchost 0.8a): the names come from the game's runtime (`mono enum`, new in pchost).
  - **IL2CPP games**: the names come from the game's metadata as it sits in memory, read once a session (about 2 s on GRIME II). The map writes many enum fields only as `valuetype` (1,796 in GRIME II): Studio now finds their real type in the object's class, so those are named too. Checked on the metadata of seven IL2CPP games (versions 27, 29, 31 and Unity 6's 39) and live on GRIME II. A game whose metadata is protected shows numbers.
- **Name the indexes by an enum** (right-click in an array opened from the field that holds it). Many games keep one value per enum entry in a plain array: Sulfur's player stats are `entityAttributes[60]`, which is `Stat_MaxHealth`. Pick the enum once and the rows read `[60] Stat_MaxHealth`, `[62] Stat_MovementSpeed`; it is kept for that field in the game's `index_enums.txt`, and **Make cheat** names the cheat after the row.
- **The Cheats tab connects again by itself when pchost was restarted.** It kept the closed connection, so **Save to SD** and the list did nothing until **Reconnect**; now it reconnects once with the same address and code, does what was asked and reads the list again (tried with a real pchost restart).
- **Replace cheat** (Make AOB hook, Hook here, Edit source) adds the cheat when it is no longer in the list, for example after pchost was restarted before **Save to SD**, instead of refusing.

## [0.14] - 2026-11-30

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.6a** for an emulator (the same as in 0.13) and **pchost 0.8** for games on the PC (new: `pchost.exe` and `breeze_mono.dll`, keep them side by side). Cheats with a Mono method (below) need pchost 0.8; an older pchost refuses them.

- **Results tab.** **Find chain**, **Methods** and **Instances** open a page each in a new tab, instead of taking the Objects view's place, so **Back** or opening an object no longer loses a search. Every page has a **filter** (`shoot` keeps 14 of a Weapon's 531 methods), **Refresh**, **Search again** and live values; its rows open, change, bookmark and make cheats as in Objects. **Find chain pages are kept per game** and come back when Studio opens the game again, each chain read again in the new run.
- **Find chain starts at once.** Before reading the game it works out which classes can lead to the target, and that took 122 s on Sulfur's 30,522 classes, with nothing on screen. It takes 1.2 s now, with exactly the same result, and the page says what it is doing.
- **Instances: find value.** Type a number: every field of every object is read again and only the objects with a field equal to it stay, the matching fields added as columns (`100` finds a 100 in `hp` and a 100.0 in `speed`; `0x32` works too).
- **Add to bookmarks** takes several rows, methods (under **Methods**; on a Mono game by name, so found again every run), and a class's fields with no object (a class view): they go into a `struct` of that class in the game's bookmark file.
- **Bookmarks:** double-click a bookmark's **address** to open it in Memory with its chain; double-click the value still changes it.
- **Code, instruction watch (F8): regs.** `rcx rdx` makes a row per address and those registers' values, each a column, as Breeze's watch keeps each caller apart (pchost 0.8; on a test program 3 objects x 2 indexes gave exactly 6 rows). With the Objects tab's map a register that points at an object shows its class, and **what it is** names the field at the address (`Unit.<isInvulnerable>k__BackingField`).
- **Code on PC games:** the mouse wheel past the top or bottom of a function goes on into the code before or after it; big functions and caves decode from a real instruction, so no line is shifted; a Mono method's listing starts at its first instruction, asked of the running game; a cave's jump back shows as its address. **Stepping follows the game** into a cheat's cave or a DLL (the listing stayed put). **At a break Studio comes above the game's window** until the game runs again.
- **Methods on a Mono game showed an earlier run's addresses** (`Weapon::Shoot` at the place it had in the run the map was made in). The map now names its run and is made again for a new one (0.6 s on Sulfur).
- **AOB cheats (pchost 0.8):**
  - **On at once.** pchost remembers where each pattern matched, as the module and offset (`aob_offsets.txt`), so a cheat in the game's own code turns on with one read the next time: 0.5 s after pchost starts on Trakonius, where it took 24 s or more. A pattern that moved (an update) is searched for in the game's own modules first, and that search is faster too (280 MB of code: 1.75 s before, 0.47 s now).
  - **Mono method.** Make AOB hook fills in the method the code is in, with its parameter types when it has overloads, and the cheat keeps it (`FC0A0B02`). When the pattern is not found, pchost has the game compile that method and looks in its code, so a method the game has not run yet can be hooked before it runs. On Sulfur, "ammo loaded" in `Weapon::Shoot` waited for the first shot; with its method it went in through the method's code in 11 ms, tried after `Shoot` had already run once (a fresh start of the game, before the first shot, has not been tried yet).
  - **Closing pchost takes its hooks out**, so the next pchost finds the game's bytes again (they used to stay hooked, and the next pchost looked for bytes that were no longer there). A hook left by a pchost that was killed is taken over by the next one (seen on Trakonius).
  - **turn it on** in Make AOB hook starts unticked.
- **pchost starts faster on a big game:** the memory map no longer holds up the Cheats tab and the cheat engine while it is read again (16 s while the game was loading).

## [0.13] - 2026-11-29

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.6a** for an emulator (the same as in 0.12) and **pchost 0.7b** for games on the PC (new: only the Files fix below; `breeze_mono.dll` is the same, keep it beside `pchost.exe`).

- **Objects: every class of a Unity game is listed.** The map gives a class's klass address only when the game's global for it has been set, which happens once the class's own code has run. Studio left out every class without one: two thirds of them in Roots of Pacha (8,778 of 13,016, HealthComponent and PlayerStats among them). So **has field** `currentHealth` listed three classes but not the HealthComponent open beside it. They are all there now. Only their statics stay unread until the game makes the global.
- **Objects > Instances on such a class** finds its klass by name (about 1 s, once a session) instead of stopping. Roots of Pacha: the 3 PlayerStats objects, the cheat's one among them, in 1 s.
- **Instances shows its errors in its own window.** A search that failed left the window on "looking for the objects of ..." for ever, while the error went to the Objects tab's status line, out of sight. **Refresh** tries again.
- **Make AOB hook keeps the script** (PC games, like Hook here in 0.12). **Add cheat** and **Replace cheat** save it in `studio_hook_sources.json`. **Edit source** on the Cheats tab and **Hook sources...** open it again; a cheat made before this is rebuilt from its code, with its jumps as labels. Adding the same cheat a second time asks whether to replace it instead of adding a copy, and a new name in Edit source adds a new cheat from the old one.
- **Make AOB hook: patterns that are unique.** When the code after the hook repeats elsewhere (a common function ending), the pattern now grows backwards from the hook until it matches only once.
- **Code tab on PC games:** functions split into chained `.pdata` pieces are named after their function, not `func_XXXX`. A right-click action straight after **Go** waits for the new listing (it could act on the old cursor).
- **Files with pchost 0.7b:** the SD card side shows its Windows paths and Windows' right-click menu (with 0.7a it had neither: pchost's SD folder is `pchost_sd`, which Studio did not know). pchost now tells Studio which folder it uses.

## [0.12] - 2026-11-28

Use with Breeze **beta129.04** or later (nothing on the Switch needs changing), **emuhost 0.6a** for an emulator and **pchost 0.7a** for games on the PC (both the same as in 0.11).

- **Cheats: changes not saved to SD are shown.** A red line above the status names each cheat that is new, edited or deleted since the list was last loaded or saved, and the button reads **Save to SD \***. Before, an edit that was never saved was lost without a word when the game started again: the game loaded the old cheat from the SD. Edits made outside the tab (another tab, a helper over PC connect) count too, since the code is read every 6 s. Turning cheats on and off does not count.
- **Code: Refresh (Ctrl+R).** The Code tab keeps the code it has read, so a hook or patch that an ASM cheat wrote afterwards did not show until Studio was restarted. **Refresh** beside Decompile reads it again (also what Callers searches on a PC game).
- **Hook here keeps the ASM source.** Add cheat saves the script with the cheat (`studio_hook_sources.json` in the game's folder). **Edit source** on the Cheats tab reopens it in Hook here, and **Replace cheat** puts the new code into that cheat. **Hook sources...** lists every saved source, including those of deleted cheats, to open, copy or delete.
- **Hook here / Patch never take a debugger break as the original.** Under a break, both used to read `brk` as the game's instruction: a hook ran it in its cave, and turning the cheat off wrote it into the game for good. They now ask the host what the break replaced, and refuse when it cannot say.
- **Set in the game:** a strip under the header shows the breaks and watches the game has now (amber when something is set, red when a thread is held); click it to remove them. Closing Studio asks whether to remove what is still set. Every break and watch Studio set is kept per game build and can be turned on again.
- **Objects > Instances:** every object of a class and its subclasses, in a window of its own, each marked live, live? or stale? by who points at it and named by its holder (`UnitManager.unitPool[10][0]`). Group by holder, filter by values (`currentHp > 0`), and add the class's fields as columns. Hadean Tactics on Lichii: all 829 Units in 4 s.
- **Cheats > What it does names each hop** on a Unity IL2CPP game with a field map: `writes 850 (int) to ForgeUI.instance > focusables[0] > _unit > currentHp`, with the value shown as its field's type.
- **Code: "also" columns on an instruction watch:** `+78 f32, +48 s32` adds a column per offset from the watched address's register (a unit's mana and team beside the HP the instruction reads).
- **Memory:** an 8-byte value counts as a pointer only when it points into readable memory (doubles, hashes and text showed as pointers: 1,177 false ones in 256 KB of Hadean Tactics' heap).
- **Files:** Windows' own right-click menu on both sides, and for a host on this PC (Lichii, emuhost, pchost) the SD card side shows full Windows paths.
- **Saved cheat files** start with `[Breeze Studio 0.12 <game> ... TID: ... BID: ...]`, so you can tell who wrote them.
- **Windows** left on a screen that is gone (a monitor unplugged, the display mode switched) come back onto the nearest one.

## [0.11] - 2026-11-26 (emuhost 0.6a and pchost 0.7a added on 2026-11-27)

Added to the 0.11 release on Nov 27, beside 0.6 and 0.7 (Studio itself, `pc_app.zip`, is unchanged):

- **emuhost 0.6a: a breakpoint inside an ASM cheat's code cave stays.** The cheat rewrites its cave on every pass, and that write went over the breakpoint, so F9 there missed the code running. Now an unchanged cave is not written again, and a real change goes in under the breakpoint. Tested on stock Eden: with 0.6 the cheat's next pass wrote over the breakpoint, and once the cave had changed it never stopped again; 0.6a kept it through every pass.
- **pchost 0.7a: What code ran with a code cheat on.** A cheat writing over a function's first bytes removed What code ran's break there (the function never showed), and **Stop** then put the old first byte back into the cheat's `jmp`, which crashed the game when that function ran next. Now the break stays and Stop leaves the cheat's bytes alone. Tested on a test program: 0.7 crashed after Stop, 0.7a ran on in all three orders.


Use with Breeze **beta129.04** or later (nothing on the Switch changed), **emuhost 0.6** for an emulator (the same as in 0.09) and **pchost 0.7** for games on the PC (new; `breeze_mono.dll` comes with it, keep it beside `pchost.exe`).

- **Unity Mono games on the PC (pchost 0.7):** a Unity game built with Mono has no IL2CPP map, so pchost reads one from the game's own Mono runtime through `breeze_mono.dll` (MOUSE: P.I. For Hire: 23,343 classes in 0.3 s, the game kept running). Objects, Memory's field names, Find chain, Pointers and Make cheat work on it. A chain starts at a class's statics, written `{Player}`, and a cheat made from it works in every run: `roots.txt` beside the cheat file names the class for a static register, which pchost fills before each cheat pass (also `{mod:UnityPlayer.dll}` and `{fn:Class::Method}`).
- **x64 code cheats, Cheat Engine style (pchost 0.7):** an AOB cheat finds its code by a byte pattern, puts a cave near it and hooks it while on; off puts the game's bytes back. Code tab > right-click > **Make AOB hook** builds one from an instruction; Cheats > **Import CE table** turns a .ct's AOB injection scripts into cheats.
- **pchost toggle keys:** a key or pad combo per cheat, with a high beep on and a low beep off, set in pchost's cheat window or Studio's Cheats tab (Toggle key...).
- **What code ran and the instruction watch (F8) on PC games (pchost 0.7):** What code ran lists every function of the exe that ran, with a **this** column (the object a method ran on). F8 on an instruction lists the addresses it reaches, so at a method's start it lists its instances. Neither writes the game's code permanently.
- **Methods:** Objects > Methods lists a class's functions with its parents' (IL2CPP, Mono, Unreal with Blueprint functions); the Code tab has **Class of this function** and **Who uses this function**.
- **Unreal, one object list for every tab:** Objects, Memory and Search shared nothing and each read the whole list. Now the first one publishes it; with pchost 0.7's new `peekn` the names are ready in 1.9 s instead of 8.7 s (Queen's Domain, 528,400 objects). Memory names fields of objects over 4 KB (it showed none). Make cheat: **= Field** keeps a value equal to another field (a count to its cap).
- **Memory stays still:** live values 4 times a second, only the rows on screen redrawn, the rows kept as they are between refreshes, and a pointer of the chain that breaks for one read is not followed (the page jumped away and back).
- **Windows:** each detached window has its own **Fit** and **Dock**; a new window grows as its rows come in until you move or resize it; **Ctrl+Tab** / **Ctrl+Shift+Tab**, **Ctrl+1..9, Ctrl+0** and **Ctrl+Space** (type a few letters) switch tabs and windows; dialogs open in the middle of the screen Studio is on.

## [0.10] - 2026-11-25

Use with Breeze **beta129.04** or later (nothing on the Switch changed), **emuhost 0.6** for an emulator and **pchost 0.6g** for games on the PC (both the same as in 0.09).

- **First start without Pillow or capstone:** a message box lists the missing packages and installs them if you say Yes (pip in a window you can watch). Before, Studio started from the .bat showed nothing at all.
- **A failed Connect says why:** "nothing answers at 127.0.0.1:6801" (nothing is listening: turn on PC connect, start emuhost or pchost), "no answer from ..." (wrong IP, Switch asleep, another network), "... is not an address"; the Start tab lists what to check. A wrong code already said where the right one is.
- **The Start tab covers every target:** a Switch, the Lichii fork, another emulator through emuhost (turn on its GDB stub first) and a PC game through pchost, each with the address and code to type.
- **README: First time** - install Python, unzip, start, and a table of what to start and type for each target.

## [0.09] - 2026-11-25

Use with Breeze **beta129.04** or later (nothing on the Switch changed), **emuhost 0.6** (added on Nov 25; released here from now on, 0.5 was in Breeze beta129.04) for an emulator, and **pchost 0.6g** for games on the PC.

- **Pointer scan keeps the chains a cheat uses (pchost 0.6g):** a pointer that can lead on through several objects is followed through all of them (only the nearest was), and the last level no longer stops early when it holds too many objects. The Killing Stone's card battle chain was missing; now it is among the first 5,000 of about 20,000, in the same 12 s.
- **Pointers tab:** pointer chains in a tab of their own, every scan kept per game. **Find target by chains** puts the place the chains reach that holds the value in the Address box after the value moved, instead of a new search. **Remove broken**, **Auto clear** (broken / not the value / not the target, once or every 3 s, never down to nothing) and **Undo**. Chains kept by a scan: 5,000 at first (was 500).
- **Faster chain reads:** `chains` (new on pchost) reads 1,000 chains a request; 5,000 in 0.17 s instead of 1.5 s.
- **Find chain on Unreal:** named fields first (The Killing Stone: 110 s, was nothing in 937 s), value rows too (Sackboy's TrophyPoints), memory read once into an index (Sackboy 70-90 s -> 16 s), progress shown in the pane.
- **emuhost 0.6:** the same core as pchost 0.6g (every route kept, `chains`); on Fast Fusion in unchanged Lichii the restart-proof coin chain is found and 696 chains read in 0.02 s.
- **Cheats > What it does** reads again every 2 s while shown. **GAS view** says "in a menu?" at a main menu.

## [0.08] - 2026-11-24

Use with Breeze **beta129.04** or later (nothing on the Switch changed), emuhost 0.5, and **pchost 0.6d** for games on the PC.

- **Beside:** when one tab sends you to another (Open in Memory, Field view, Jump to target, Open in Code...), that tab opens as a window of its own next to the one you were in, fitted to what it shows, instead of taking its place. The next action of the same kind reuses that window. A check box in the header turns it off.
- **Mouse back and forward buttons** step through the views of Memory, Objects and Code. Memory and Objects got Forward.
- **Fit** (header) makes the window as small as it can be with everything in the tab shown, and **rows** sets the most rows Fit gives one table or list. **On top** keeps Studio and its windows above the game.
- **Cheats and Bookmarks keep up by themselves:** a cheat added, removed or switched elsewhere shows within 1.5 s (an edit you have not applied is kept); a bookmark added from Memory, Search, Workbench or Objects shows without Reload.
- **pchost 0.6d:** cheats run while the game is paused, so a Resume Game cheat can resume it (only F9 could).
- **Fixed:** the Objects tab lost **(attributes, GAS)** once the Unreal class list was read; a class whose parent is missing from the map showed gaps instead of the inherited fields; bookmarks from Objects landed in the Bookmarks group when that group came later in the file.

## [0.07] - 2026-11-23

Use with Breeze **beta129.04** or later (nothing on the Switch changed), emuhost 0.5, and **pchost 0.6c** for games on the PC (the same as in 0.06).

- **Memory tab, like Breeze's Memory Explorer:** a pointer chain on top (`main+44298C0 › +B8 › +0 › +30 › +208 › +20`) with the step the cursor is on highlighted; picking a row moves its offset, following a pointer adds a step, **◀ / ▶** walk the chain (steps gone back from stay greyed), pages move the cursor. Each read resolves the chain again, so the view follows an object the game moves. Chains come along from Bookmarks, Objects, pointer scans and Cheats.
- **Field view in Memory:** when the cursor is in an object Studio knows (Unity, Unreal), the page is that object, field by field, with each field's own type.
- **Smart display:** one detected value per row (pointer, double, float, text, integer, 32.32 fixed); **Detection...** sets each detector's limits, on/off and order. Right-click > **Show as** sets one value's type by hand, kept per game.
- **Make cheat and bookmarks from Memory:** the row's chain from main and a store of the value you set; Add to bookmarks (Studio) or to Breeze's bookmarks; Copy chain.
- **Cheats > Jump to target** goes to the cheat's last address (the value it writes) with its pointer chain, which the cheat reader now follows through `5`, `7`, `9` and `4` opcodes.
- **Value pop-up:** editing a value (Memory, Workbench, Objects, Bookmarks, a cheat line) shows it as decimal, hex, float 32 and float 64 at once; type in one, the others follow. On a cheat line the opcode sets which words are the value and how wide (`400E0000 00000000 00002710`: 8 bytes).
- **Search: a label column** names the field each candidate sits on (`TextTween+20 target`, `Entry<int, int>[]+2C [0].value`).
- **Unity:** Field view, labels and Find chain work inside arrays (a dictionary's entries: coins in Land of Glarefall are `BagData.instance > basedata > _entries > [0].value`). Field view stopped working for the rest of a session after one array address: fixed.
- **Memory: Open in Memory on the page already shown** now picks its row (it did nothing).

## [0.06] - 2026-11-23

Use with Breeze **beta129.04** or later (beta129.06 has the same GAS cap rules on the Switch), emuhost 0.5, and **pchost 0.6c** for games on the PC.

- **GAS attributes (Objects tab, Unreal):** **(attributes, GAS)** lists every attribute of the player with its value and cap, found by reflection. Pick several, right-click > **Make cheats (attributes)...**: fill-from-cap and set cheats with off cheats, **Add all**, then **Try them** checks each one on the game. Caps are paired as `XMax`, `MaxX`, `CurrentX` > `MaxX`, `HealthPower` > `MaxHealth`, or set by hand.
- **pchost 0.6c:** Unreal 5.8 names on the PC (Revenge of the Mage had every class as "None_<n>"). Delete `ue_profile.ini` of a game that 0.6b mapped that way.
- **Studio reads Unreal 5.8 fields:** the Objects tab showed no fields on a 5.8 game.

## [0.05] - 2026-11-23

First release on its own. Use with Breeze **beta129.04** or later on a Switch (nothing on the Switch changed), emuhost 0.5, and **pchost 0.6b** for games on the PC (0.6a replaced 0.6 in this release on Nov 23; 0.6b was added beside it the same day).

- **pchost 0.6b: Unreal maps on Moadra.** 0.6a took a table inside the exe for the object list (40,000 objects, no player) and a world pointer that is empty between levels; 0.6b finds the real list (107,022 objects) and GWorld. Maps built with 0.6a: delete `ue_object_array.txt` and `ue_profile.ini` and build again.

- **pchost 0.6a: cheat window.** A list of the cheats with a check box each opens when the cheat file has cheats (Ctrl+Alt+C shows or hides it), so cheats can be switched without Studio or Python. A tick is saved in `toggles.txt`; folders show as headings, and a Keys column names the buttons a key cheat waits for.

- **pchost 0.6: Unity games on the PC.** A Unity IL2CPP game's code is in its `GameAssembly.dll`, not the exe: main is now that dll, so the IL2CPP maps are built (Void Reaver: 56,224 methods, where 0.5 found none). A Unity cheat made with pchost 0.5 has to be made again.
- **Find chain for Unity (Objects tab):** Field view of a found value, then right-click it > Find chain to this object: the pointer chain from main to the value, ready for Make cheat (Void Reaver's money in 1.4 s). On a pointer, the chains to the object it points at.
- **has field** marks the matching fields of the class you pick; **matching only** shows just them.
- **Unreal games on the PC:** the class list is read (Boltgun), maps and sets open as lists, and Field view of a value inside an array, map or set opens that container.
- **The title names the program on 127.0.0.1** (pchost, emuhost, the Lichii fork) from what it answers, not the name saved for 127.0.0.1 in the connection list.
- Studio has its own version number, shown in its title: 0.05. Before this, Studio came in Breeze's releases (beta129.00 to beta129.04, in `pc_app.zip`).
