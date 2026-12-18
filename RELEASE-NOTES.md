# LightOSX by DJDP - release notes

Version numbers: the number in **Settings > About, app & shortcuts** (and in the window title and the Windows file properties) is LightOSX's own version. The "44.7.0" you may see elsewhere is the Electron engine (the program LightOSX runs inside), not LightOSX itself.
New features raise the middle number (2.1.1 -> 2.2.0), fixes only raise the last one (2.1.1 -> 2.1.2).

## 2.14.0 - 16 Dec 2026
- **Fixtures tab: a Modern layout, switched on by default** (like FreeStyler). Your groups are listed on the side or along the top (Settings > Look & size > Fixtures and groups layout). Choose a group and its fixtures fill the main area. **+ Add fixtures** is the menu for putting fixtures in the group, and **Name, icon, picture** lets every group have its own name, an icon or a small picture of your own. You can also drag fixtures onto a group in the list. The old page of group cards is still there as **Classic**. Both are in Settings.
- **DMX 512 map is bigger for touch.** New "Cell size" menu (Small, Large, Extra large, Huge). Large is the default and Extra large is used on a touch screen.
- **More protocols.** The network output menu now has **DDP** (WLED and pixel controllers, UDP 4048) and **WLED UDP realtime** (UDP 21324) next to Art-Net and sACN. New **OSC control input**: TouchOSC, QLC+, Resolume, Max or TouchDesigner can switch pads, Blackout, the master and the chase (Settings > Home Assistant & network control). **Not included: KiNET.**
- **Home Assistant fixes** (also in 2.13.1): the setup text works with Home Assistant 2026.6 and newer (the old `platform: template` switches were removed there) and the switches show the real state through the new `/api/state`; commands sent in the first 8 seconds after start were ignored while replying "ok"; a command sent while the window reloads now gets a 503 instead of a false "ok".
- **LaserCube and IDN lasers got wrongly converted frames** (they were converted to Ether Dream format for every protocol). Fixed. **Still never tried on a real LaserCube or IDN device.**
- **What was tested:** the Modern layout, OSC, DDP, WLED and the DMX cell size were run on Windows in the new native build (3.0.0-alpha.6) with simulated senders and receivers. The Windows Electron package was started once with these changes. The Linux and macOS packages were only repacked, not started. Nothing was tried on real WLED, a touch screen, or a real OSC app.
- Only the page, main.js, preload.js and the version number changed; the Electron engine is as in 2.13.0.

## 2.13.0 - 6 Dec 2026
- **Built for long unattended runs, and tested for it as far as I can here.** I can not promise "never crashes" on every computer for days, and 2.13.0 does not claim it. What it does: it recovers by itself from the failures that end a long run, and the things that grow over time are capped.
  - **Hang watchdog (new):** if the window stops answering for about 45 seconds, LightOSX reloads it by itself (at most once a minute) and writes `watchdog reload` to LightOSX-log.txt. Settings are already saved, so it comes back as it was; running pads and shows stop.
  - **Memory safety valve (new):** if the window's memory ever passes 3 GB it is reloaded before the system can kill it.
  - **Health line (new):** every 10 minutes LightOSX-log.txt gets one line with uptime and memory, so a slow leak shows up in the numbers.
  - **Already there and checked:** a crashed window process is reloaded; uncaught errors are logged instead of closing the app; the display and computer are kept awake while the app runs; background throttling is off; the log file is cut at 400 KB; settings are written to a temporary file and then renamed, so a power cut cannot leave half a file; lost USB, serial and network outputs reconnect by themselves; only one copy of the app can run.
  - **Stale Art-Net senders** are now forgotten after a minute (before, each one stayed in the table for the whole run).
- **Tested on Linux (not Windows or macOS):**
  - **Soak:** 14 minutes with 16 lights, 14 plugins on, 8 Art-Net outputs at 30 frames a second with ArtSync (about 166,000 packets, none lost to errors), 8 universes arriving from two senders at 40 per second, a random pad switched every 50 ms on average and a tab change every 4 seconds. The page's JavaScript memory stayed flat at 6 to 12 MB, the number of page elements and listeners stayed level, the frame loop took 0.5 to 3 ms and no frame error appeared. Total memory of all LightOSX processes rose from 0.9 GB to 1.1 GB in the first 8 minutes and then stayed level for the remaining 6.
  - **Recovery:** the window process was killed and came back by itself; the page was frozen for 80 seconds and the watchdog reloaded it after about 45 seconds.
  - **Not tested:** 24 hours or more, Windows, macOS, real USB or serial adapters, Bluetooth strips, real MIDI controllers, audio capture over days, Link. Those depend on drivers and hardware I can't run here. If it does stop on your machine, send LightOSX-log.txt (Help menu > Open log / settings folder): the last lines say why.
- **For a machine that must run all night** (see the user guide): turn off sleep and automatic updates restarts, start LightOSX at login, use a wired network for Art-Net, and put the computer on a UPS.

## 2.12.0 - 5 Dec 2026
- **Art-Net: sending and receiving many streams at once, checked end to end.** Tested on the Linux build with simulated senders and nodes on the loopback network: 8 universes received at the same time from two senders, 4 Art-Net outputs (universes 10 to 13) sent at 30 frames a second each to one address, ArtSync after every frame, replies to ArtPoll, node listing, timecode in and out, triggers and commands in and out, ArtAddress and ArtIpProg packets checked byte by byte. **Not tested:** real Art-Net nodes, consoles or visualizers; nothing here has touched your hardware.
- **Several senders on one universe no longer fight.** Before, two consoles sending the same universe overwrote each other (last packet won). Now Settings > DMX & interfaces > Receive DMX has **Several senders on one universe**: **HTP merge** (default, highest value wins, the usual way to merge two consoles), **LTP** (newest sender wins) or **Primary sender** (type its IP; the others are the backup and take over when the primary is silent for 2.5 seconds). sACN sources are compared by priority first. The status line lists the senders per universe.
- **New Settings > DMX & interfaces > Art-Net tools** (desktop app):
  - **Find Art-Net nodes** (ArtPoll): sends the poll on every network, lists each node with IP, name, and the Art-Net universe of each output and input port. Per node: **Locate** and **Normal** (identify light), **Set output universe** (ArtAddress) and **Set IP** (ArtIpProg, asks first). LightOSX also answers ArtPoll, so other software sees it as a controller.
  - **Many outputs at once:** type an address, the first Art-Net universe and how many; it creates one Art-Net output per universe (LightOSX universe 1 = first). Press Connect on each (or leave them to reconnect on their own).
  - **Send ArtSync after every frame** (frame sync across nodes).
  - **Timecode (ArtTimeCode):** send from the Show playhead (24, 25 or 30 fps, to one address or broadcast) and/or follow received timecode (moves and starts the Show playhead; it re-syncs when it drifts more than a quarter second).
  - **ArtTrigger and ArtCommand:** received ArtTrigger key 1 (macro), 2 (soft key) or 3 (show) with subkey N, or key 0 with the digit N, presses position N of the selected pad bank. ArtCommand text `pad=N` and `blackout=on` / `off` (joined with & or ;) is understood. Both can be sent from the same panel. A log shows what arrived.
  - **Record and play back the output:** records what LightOSX sends (1 to 32 universes, 30 frames a second, up to about 40 MB), plays it back (loop optional) through the normal outputs, and saves/opens `.lxrec` files.
- **Art-Net universe numbers** go up to 32767 (the 15-bit port address). Receiving and the new tools are desktop-only because a browser page cannot open network ports; the single html file still sends and receives through bridge.py or bridge.js as before.
- **From your list, what is NOT in LightOSX 2.12.0 and why:** **ArtRdm** (remote device management; needs the RDM discovery and transaction layer and a real RDM device to test against), **ArtVlc** (visible light communication; very specialised), **ArtFirmwareMaster** (pushing firmware is manufacturer-specific and can brick a node; use the maker's tool), the **standalone SD-card recorder/player** (a separate hardware node does that; the new recorder here plays back inside LightOSX). Everything else in the list is covered; see the Art-Net section of the user guide.

## 2.11.0 - 4 Dec 2026
- **Nine new built-in plugins** from your "Custom Plugins Collection" PDF, rewritten for the real LightOSX plugin interface (the PDF used calls LightOSX does not have, such as `init`, `destroy`, per-universe `setChannel(universe, channel, value)`, `fixture.address` and `fixture.universe`). All are off until you turn them on in Settings > Plugins, can be deleted like any plugin, and are also in the `plugins` folder as .js files you can add to any LightOSX 2.11.0:
  - **Live FX** (Stage tab): hold buttons for quarter-note strobe, eighth-note strobe, a 2-bar build riser that ends by itself, and a white blinder with an optional tilt value. Uses the running tempo (or a tapped or typed one). Lets go of every channel when you let go.
  - **Auto haze (interval)** (card in Plugins): bursts for haze and fog machines (interval, burst length, output %, fan %), a hold-to-burst button and a progress bar. Finds machines by name or channel names.
  - **Cue prompter** (Stage tab "Cues"): song cues with target BPM, notes and a DJ pad each; Fire cue presses the pad and moves on; stopwatch. Editing is inline (the PDF used pop-up boxes, which do not work in the desktop app).
  - **DMX monitor** (Stage tab): 32 x 16 live grid of a universe with fixture and role on hover or tap; only updates while visible.
  - **Stage heatmap** (Stage tab): overhead additive glow of every light in its live colour, with walls, boxes and beam wedges.
  - **Companion / Stream Deck bridge** (card in Plugins): WebSocket client to a server you run. Sends pad states; obeys pressPad, releasePad, setChannel, releaseChannel and getState. Off until you press Connect; channel numbers are 1-based across all universes; incoming values are checked.
  - **DIP switch calculator** (Stage tab "DIP switches"): clickable 10-switch calculator and a table of every light with its universe, address range and switch pattern (address 512 = all nine off).
  - **Rig tester** (Stage tab): raw channel stepper (any universe) and a smart colour walk (red, green, blue, white or amber, pan/tilt). Releases everything when stopped or when you leave the tab.
  - **Theme skin** (card in Plugins): High-contrast daylight, Sunlight amber, Studio slate and custom colours for the app variables. If you also use Colour schemes, turn that one off.
- **Plugin interface additions (API 2.2):** `LX.releaseChannel(index)` (give a held channel back to the show; before, plugins could not), `LX.bpm()` (the running tempo), `LX.fixturePos(fixture)` (position on the current stage as 0-1 fractions, or null), and `LX.pads()` now includes `active`. Old plugins keep working.
- **Overlap with older built-ins:** Setlist and notes, Fixture walk test, DMX scope, Fog and haze timer and Colour schemes stay as they are; the new ones are separate, differently named plugins, so nothing you use changes.
- **Tested:** Linux build under xvfb: all nine switch on and off cleanly (tabs added and removed, channels released, theme removed), blinder and strobe values on the DMX output, 512-cell monitor, 3-row DIP table, cue moves on, heatmap screenshot, rig stepper holds and releases a channel, bridge talks to a real local WebSocket server (state out, setChannel and pressPad in, garbage ignored), haze burst values, theme applies. **Not tested:** real haze machines, Companion or Stream Deck themselves, Windows or macOS.

## 2.10.0 - 3 Dec 2026
- **Nothing switches on by itself at start-up.** On Windows, with no MIDI connected, Blackout and a purple pad were already on after opening. For the first 8 seconds after LightOSX starts, a pad press that did not come from your own click, tap or key is now ignored (MIDI, audio reactions, scripts). If one is ignored, a notice names the pad and where it came from (for example "MIDI note..." or "audio band"), so the real source can be found. I could not reproduce the original cause on the test machine; this blocks it whatever it was. **Please tell me if the notice ever appears and what it says.**
- **Undo and redo for everything you save.** New buttons **↶ ↷** in the header and **Ctrl+Z** / **Ctrl+Y** (or Ctrl+Shift+Z) on the keyboard (Cmd on Mac); they do not take over while you type in a text box. Covered: patch (fixtures and their settings), groups, stages (2D and 3D), custom profiles, DJ pads and banks, MIDI mapping, Simple Desk presets and custom pages, outputs and universes, audio band reactions, plugin on/off and Show settings. A step is everything done within about a second. Up to 40 steps are kept until you close LightOSX. Undo and redo restart the LightOSX window (about a second) and bring you back to the same tab; whatever is playing right then (a show, a held pad) stops. Not covered: live things like which pads are on, fader positions that are not saved, and very large saved items (long shows over about 150 KB are left as they are).
- **Lights can shine upward.** Tilt from straight down now goes from 0 to 180: 90 is sideways, **180 is straight up**. In the 3D stage a floor par with a tilt of 180 draws a beam to the ceiling. A new **Ceiling (m, whole stage)** box in the 3D light panel stops upward beams there. Tilt over 90 was cut back to 90 whenever settings were loaded; fixed.
- **3D grid.** A **3D grid** tick box next to the camera buttons in the 3D stage draws grid lines on the back wall, both side walls and the ceiling (ceiling height from the Ceiling box, otherwise 3 grid squares). Remembered between runs.
- 2D and 3D stage keep editing the same data, as before.
- **Tested:** Linux build under xvfb: the start-up guard (press blocked at start, works later), the upward beam drawing in 3D with a screenshot, the 3D grid, undo through the header button (value restored, tab kept, redo available) and the older UI tests. **Not tested:** Windows or macOS, a real controller, or the original start-up cause.

## 2.9.0 - 3 Dec 2026
- **Stage sub-tabs are named by what they show.** With the **3D stage view** plugin on, the tabs read **2D stage** and **3D stage**. With it off there is just **Stage**.
- **Plugins can be deleted, built-in ones too.** Every plugin in Settings > Plugins now has a **Delete** button (it asks first).
  - **Reset all** brings every deleted built-in plugin back and switches the built-in ones to their normal defaults. Plugins you added from a file stay installed but are **switched off** until you turn them on again.
  - **Importing a settings file** keeps a built-in plugin deleted if it was deleted when the file was exported. Plugins you added from a file stay installed but are switched off after the import, whatever the file says.
- **Show tab with sub-menus.** The Show tab now has four buttons under the transport: **Timeline** (lanes, clips, waveform), **Queue & library**, **Pads & ambient** (show actions on DJ pads, ambient sound) and **Options** (mood, colours, flashes, strobe, regenerate). Song title, import buttons and the play controls stay on top the whole time. The last sub-menu you used is remembered.
- **DJ pad MIDI: you choose how controller pads work.** MIDI Control now has a **DJ pad MIDI** list:
  - **Both ways** (default, as in 2.8.0).
  - **Old way: learn each pad** (Learn mode, click a pad in DJ Pads, press the controller pad). Bank pad positions are ignored and their card is hidden.
  - **New way: bank pad positions** (controller pad N plays position N of the selected bank). Pads learned one by one are ignored.
  - Entries that the choice switches off stay in the mapping list, greyed out, and come back when you pick Both ways. Bank buttons and Hold/Latch switches work in every choice.
- **Instructions no longer assume one set of equipment.** The README, user guide, Linux readme and the hints in the app talk about any DMX interface, light, Bluetooth strip or DJ controller; brand names are only given as examples.
- **Tested:** Linux build under xvfb / Chrome DevTools: tab names with the 3D plugin on and off, deleting a built-in plugin (still gone after a restart), Reset all (deleted built-in plugin back, added plugin installed and off), the import rules (deleted stays deleted, added plugins stay installed and off), the four Show sub-menus and their screenshots, and the three DJ pad MIDI choices with simulated controller messages. **Not tested:** any of this on Windows or macOS, or with a real controller.

## 2.8.0 - 30 Nov 2026
- **Fixtures tab: bigger things to press.** Buttons, the ▾ arrow, drag handle, Move, text boxes, drop-downs, colour boxes, checkboxes and sliders on the fixture cards (and the toolbar above them) are now larger, and compact cards have more room.
- **Lights flashing with the show stopped and every pad off: found a likely cause and added two tools.**
  - When the audio input is running (Audio tab: microphone, sound device or system sound), the six audio bands move the lights **by themselves**, with no chase and no pad: the default settings give Mid Bass a pulse, Low Mid colour changes, High a flash and so on. Music playing near the microphone makes the lights flash even though nothing in LightOSX is playing. That is how Audio & EQ Detection works, but it was easy to forget.
  - New header button **🎧 On/Off ("Audio to lights")** turns that off in one tap: meters, BPM and song-structure detection keep working, but the audio no longer moves the lights. It is remembered.
  - New header button **💡 n** shows **what is driving the lights right now** (a playing chase, audio reactions, any pad that is on, held Simple Desk faders including Quick Groups / Walk test / Look snapshots, a playing show, a snapshot pad, DMX input, Ableton Link) with a **Stop** next to each and **Stop everything**. If the list is empty but lights still move, the fixtures themselves are in a built-in auto or sound mode, or another controller sends DMX to them.
  - I could not reproduce your exact setup, so if it happens again with 💡 showing 0, tell me what was plugged in and what the lights did.
- **Quick Groups now lights the lights.** Colour taps only set red, green and blue, so lights with a **Dimmer** channel (most pars) stayed dark at dimmer 0. A colour tap now also raises the dimmer (and sets white where there is a white channel); the slider sets brightness for lights with or without a dimmer channel. New **Release all** button; turning the plugin off releases everything.
- **Saving to a pad tells you which bank.** Every list of pads you choose from (Snapshot desk to pad, Screens to pad, Save scene to pad, Show pad assignment) now says "Bank B (name) · position 9 (row 2, column 1)", and the Save-to-pad list is grouped by bank. After saving a scene, LightOSX switches the pad grid to that bank and flashes the pad.
- **MIDI: controller pads that follow the bank (no learning pad by pad).** New card in the MIDI tab: **Bank pad positions**. Press **Learn pads in order** and hit your controller's pads 1, 2, 3… once (or **Fill** consecutive notes, for example 36 up). From then on **controller pad 1 plays the top-left pad of the selected bank, pad 2 the second**, and so on; choose the bank in DJ Pads, in the new bank buttons in the MIDI tab, or learn **previous bank / next bank** buttons on the controller. A held pad is released on the pad that was pressed, even if you change bank meanwhile. Your existing one-pad-one-control mappings still work.
- **Show: album art, BPM and key.** The queue and library rows now have a cover picture, BPM and key columns, and the song that is playing is shown big above the timeline. **Key shown as**: letters (Am, F#m), numbers and letters (8A) or both. Covers, BPM and key are read from the song's tags (MP3 ID3, FLAC, M4A); LightOSX also works the key out from the sound when there is no key tag (a good guess for most dance music, less sure on tracks with little melody; "(detected)" marks it). **Find keys & covers** fills in songs you imported earlier (it needs the file to be linked or on disk). Covers are stored as small pictures on this computer.
- **Tested:** Linux build under xvfb / Chrome DevTools: audio to lights on and off with a stub analyser (255 vs 0 on the dimmer), the sources list and Stop, Quick Groups on dimmer RGB lights, the bank text on pickers, MIDI learn-in-order, bank switching with the same controller pad playing different pads, bank buttons and Fill, key detection on synthetic C major, A minor and F# major progressions, ID3, FLAC and M4A tag and cover reading from files built in the test, and the rows and the key format switch. **Not tested:** your Pioneer FLX4 (its pad notes), Windows or macOS, or real songs and real covers, so key and cover results on your library are unproven.

## 2.7.0 - 29 Nov 2026
- **Fixtures tab: cards now size themselves.**
  - Each group lays its cards out by how many lights are in it and how wide the window is: 3 lights in a group fill the row as 3 wide cards, 6 compact cards go 6 across, and expanded cards go up to 3 across (they were too thin before).
  - A tall expanded card (a laser, screen, pixel bar or any light with 14+ channels, or 7+ channels for two columns) now spans 2 or 3 columns and flows its settings across them, so you scroll less. The **⇔** button on an expanded card sets its width yourself (auto, 1, 2, 3).
  - New **Per row** list in the toolbar (Auto, 1 to 6, 8) sets the most cards side by side. The board re-fits when you resize the window.
- **Stage tab: DMX 512 is now the first sub-tab and the one you land on.** New **channels per row / per column** setting above the map (0 means automatic): pick "channels per row" and a number such as 16 for 16 across, or "channels per column" for columns that run down. Saved.
- **Colour schemes and True-black OLED are now one plugin.** OLED is a choice in the Colour schemes list. If you had the OLED plugin on, it is switched to the OLED scheme automatically.
- **Ten new built-in plugins** (all off until you turn them on in Settings > Plugins; each adds a tab next to DMX 512 and Stage):
  1. **Beat monitor**: huge BPM and beat squares, tap, plus/minus, half/double; follows Ableton Link when on.
  2. **Spectrum view**: the six audio bands, levels and thresholds, left/right level, big enough to see across the room.
  3. **DMX scope**: up to four channels as a moving graph of the last ten seconds.
  4. **Touch pads**: every DJ pad as a big touch button (press and hold), with search.
  5. **Setlist and notes**: your songs with BPM and notes; ▶ puts that BPM on the lights, Next steps down the list.
  6. **Palette painter**: 12 palettes plus a random one, painted onto the current chase in one click, with undo.
  7. **Set timer**: elapsed and remaining time of your set, warnings at 10, 5 and 1 minute, optional blackout at the end.
  8. **Fog and haze timer**: a burst of set length every set number of seconds on a DMX channel; Stop and turning the plugin off release the channel.
  9. **Fixture walk test**: lights your fixtures one at a time in white so you can check addresses and cabling; releases everything when it stops or you leave the tab.
  10. **Look snapshots**: save what the lights are doing into 8 slots and recall with a fade; held like desk faders, with a Release button.
- **Fix: Quick Groups did nothing with the built-in colour profiles.** It looked for channel roles that only some profiles have; it now also finds Red, Green, Blue, White and Dimmer by channel name.
- Stage sub-tab buttons now wrap to a second line when there are many plugin tabs.
- **Tested:** Linux build under xvfb / Chrome DevTools: the group and card layouts (3 lights in 3 columns, tall card spanning 3, Per row 2), the DMX tab order and per-row/per-column grids, the OLED migration, and every plugin's main actions (BPM buttons, palette paint and undo, setlist BPM, walk test hold and release, fog burst and stop, look save/recall/release, timer, touch pads listing, enable/disable without leftovers). **Not tested** on Windows or macOS, on a real touch screen, or with a real fog machine: check your machine's own safety limits before using the fog timer.

## 2.6.0 - 29 Nov 2026
- **Ableton Link (new built-in plugin, desktop app).** Settings > Plugins > **Ableton Link**. Turn it on and LightOSX joins the Link session on your network (Ableton Live, other Link apps, phones): the chases follow the shared **tempo and beat**, so a step changes exactly on the beat, and a BPM change made in LightOSX (slider, tap, buttons) goes to everyone else. Options: follow or not, send my BPM or not, and a **Nudge** in beats to shift the lights earlier or later than the music. A row of four squares shows the beat (magenta is beat 1). Link shares tempo and beat only: no audio, no bar count from other apps, and start/stop sync is not sent.
  - Written in JavaScript (`linkpeer.js`) from the open Link source, not Ableton's own library, and not made or endorsed by Ableton. It uses UDP multicast on port 20808, so a firewall must allow it.
  - **Licence note:** `linkpeer.js` is based on Link, which is GPL-2.0-or-later. If you give LightOSX to other people, the GPL applies to that file and, as part of one program, you should treat the whole app that way. For private use there is nothing to do.
  - **Tested:** Linux build under xvfb against the **real Link C++ library** (built from github.com/Ableton/link) on the same computer: LightOSX joined a Link session and took its tempo (133 BPM) with the beat matching to under 1 ms; an older LightOSX session was kept when a newer Link app arrived; tempo changes went both ways with no jump in the beat; the plugin in the real app locked the chase position to the Link beat, sent a BPM change to the C++ peer, and stopped cleanly when turned off. **Not tested** with Ableton Live, Rekordbox, a phone, Windows or macOS, or across two computers (Wi-Fi multicast can be flaky; an Ethernet or good router is safer).
- **Fix: building the desktop app from source left out `laserdac.js`.** The `files` list in `package.json` now includes `laserdac.js` and `linkpeer.js`. (The packages delivered so far were assembled by hand and already contained it.)

## 2.5.0 - 29 Nov 2026
- **Stage depth.** New **Stage depth (m)** box next to Stage width, with an **Auto** button. Auto keeps the usual 16:9 shape (width x 9/16). The 2D stage picture takes the shape of width by depth, and the 3D floor, beam lengths, walls and plugins (`LX.stage().dm`) use the same depth. It is saved per stage. Changing the width while depth is Auto keeps 16:9.
- **LaserCube, IDN and Helios laser drivers (new, built in).**
  - **LaserCube** (WiFi / Ethernet) and **IDN** (network) work in the desktop app over UDP. **Find lasers on the network** now looks for Ether Dream, LaserCube and IDN units and fills in the protocol and address. A LaserCube runs at its own DAC rate, so the points-per-second setting is ignored for it. IDN does not check acknowledgements.
  - **Helios** (USB) uses WebUSB, so it works in the desktop app and in Chrome or Edge. Frames are sent "play once", so the laser turns off if LightOSX stops sending. Windows needs a WinUSB-compatible driver for the Helios; Linux needs USB permissions (udev).
  - All three go through the same safety rules as before: off at every start, arm plus confirm, *Stop now*, no-laser zone applied per point.
  - **Tested:** Linux build under xvfb / Chrome DevTools against simulated LaserCube and IDN devices (UDP packets decoded against the formats in the public reference code: nannou-org/lasercube, DexLogic idtfPlayer, Helios SDK) and the Helios frame bytes checked against the SDK layout. **No real LaserCube, IDN unit or Helios was available. These drivers have never driven a real laser.** The simulators were written from the same sources, so the tests show the code is consistent, not that a device accepts it.
- **Not in this version:** Ableton Link (planned for 2.6.0).

## 2.4.0 - 27 Nov 2026
- **Fix: lasers and moving heads only shone straight down / ignored their direction.** In the 3D view a moving head ignored the aim you set and followed only its pan and tilt (which sit at the middle = straight down), and a laser ignored Aim direction and Tilt. Now:
  - **Aim direction (°) and Tilt from straight down (°)** are in the 3D inspector for every light, including moving heads, and are new in the 2D light panel (Stage tab, next to Beam width). 0° is to the right, 90° toward the audience.
  - A **moving head with an aim set points there**; its pan/tilt channels then move it away from that spot (a pan or tilt channel at 0 counts as "not driven" and is ignored, so an idle head stays on its aim).
  - A **laser follows the aim** in 2D and 3D, and Tilt lifts its beams off the near-horizontal default.
  - Without an aim, behaviour is unchanged.
- **3D view: walls and boxes cut the light.** Beams and their floor patch stop at a wall or box (using its height), like the 2D Stage tab.
- **3D view: fixed-aim cue.** A light with a fixed aim shows a white line from the light to a white cross on the floor where it is aimed, even when a wall stops the beam first.
**Tested:** Linux build under xvfb / Chrome DevTools with screenshots: a mover with Aim 0° / Tilt 60° throws its beam to the right with the cross cue; a wall in the way stops the beam; a laser with an aim draws in 3D and 2D without errors; the 2D Aim field appears when you click a light and saves (a value with no Tilt gets 40°). **Not tested:** touch, Windows, macOS, real moving heads or lasers (so I cannot say your own heads' pan/tilt channels behave as assumed), and beams from several lights through several walls.
**Still not built (and why):** LaserCube / Helios / IDN drivers (cannot verify the formats here; plugins can add them), a stage depth setting, Ableton Link (only if fully working, which I cannot verify).

## 2.3.0 - 26 Nov 2026
- **Stage backup and restore:** Back up stage / Restore stage buttons next to the Stage and DMX 512 tabs. A backup is one .json file with every stage (walls, boxes, texts, picture) and where each light sits (2D and 3D, size, direction). Restore asks first, then reloads the app.
- **DMX 512 map:** a summary bar for the open universe (patched vs free channels, number of free blocks, largest free block and where it starts) and a coloured strip; fixtures with 6 or more channels (moving heads, lasers, pixel bars) get a violet outline on the map.
- **Next free address:** a button under Start addr in Patch fixture fills in the first universe and address where the fixture (times quantity and gap) fits.
- **3D view camera presets:** Front, Top, DJ Booth POV and Orbit (turns slowly until you press it again). Needs the 3D stage view plugin on.
- **DJ Pads:** a Find box above the pads (hides pads that do not match the name) and a cyan outline on the last pad triggered (also from MIDI).
**Tested:** Linux build under xvfb / Chrome DevTools: backup and restore round trip with a changed light position, a wrong file is refused, summary numbers and violet outlines for two 8-channel movers, Next free address (universe 1, address 17 after 16 patched), camera presets set the expected view values and Orbit turns, pad filter hides non-matching pads, last pad outline. **Not tested:** how the Front/Top/DJ Booth views look (angles are my guess; tell me if one is wrong), the file picker for Restore, touch, Windows, macOS, any real hardware.
**Not built:** wall/box beam clipping and fixed-aim direction cues in the 3D view (needs a change to the 3D drawing); say if you want it as 2.3.x.

## 2.2.0 - 26 Nov 2026
- **Three more built-in plugins** (Settings > Plugins, off until you turn them on), rewritten from your plugin files against the real plugin API: **Laser WebSocket bridge + zone** (adds the "WebSocket DAC bridge" network laser driver, a no-laser zone applied before sending, and a Panic blank button), **True-black OLED (cyan / magenta)** and **Quick Groups tab** (colour and dimmer per group or light; holds channels like Simple Desk faders, release them in Simple Desk).
- Fix: the user guide header said 1.14.0; it now says 2.2.0.
**Tested:** Linux build under xvfb / Chrome DevTools: the three plugins register, turn on and off, the driver appears, the OLED colours apply, the Quick Groups tab opens; the bridge's zone blanking and packet format in a script. **Not tested:** any real laser or helper program, the Settings > Plugins card layout, Windows, macOS. **Not built yet:** stage backup/restore, DMX 512 free-block summary and auto-patch, 3D wall clipping and camera presets, pad filter.

## 2.1.1 - 25 Nov 2026
- **Collapsed groups:** a collapsed group no longer leaves a tall empty box; it is the header plus a row of chips (name and live colour of every light).
- **Laser pro:** the "No-laser zone (where the audience is)" heading and the other bold headings are no longer cut off.
- **Touch on the Stage (2D and 3D):** bigger touch targets, **☝ Select several**, a turn handle on a selected light, turn/length/thickness handles on a selected wall, pinch to zoom in 2D and 3D, two-finger turn in 3D, a *Height* drag mode in 3D, and − / + buttons on every number in the Stage and 3D panels. The panels above the Stage and 3D views keep their height so the picture no longer jumps while you drag.
- **Interface size:** the slider now goes from 10% to 300% (was 70% to 150%, briefly 30% to 150% in 2.1.0), and fit-to-window may use the same range.
**Tested:** Linux build under xvfb / Chrome DevTools with emulated touch: a finger dragging a light, the light turn handle (75°), the wall length handle (3 m to 4.4 m), pinch zoom (100% to 143%), 3D height mode by touch (3 m to 4.7 m), 3D pinch zoom, the group collapse and laser panel layouts (screenshots), and the earlier Stage, scene and plugin tests again. **Not tested:** a real touch screen, Windows.

## 2.1.0 - 24 Nov 2026
**Fixtures tab**
- The empty-patch message is centred. The arrow on a card no longer sticks out of it (long cards such as Bluetooth strips wrap), and a screen's expanded settings stay inside the card. **Expanded** can now be shrunk card by card with the arrow; **Compact** opens one card at a time as before.
**Screens**
- **Pixel matrix:** pixel count follows the screen's shape and resolution (or choose columns and rows, up to 256 × 144), **pixel shapes** (square, circle, diamond, wide and tall rectangle, hexagon, triangle, star, ring, plus), **reacts to sound** (brightness, bass, kick flash, equalizer, speed) and **my own colours**.
- **📸 Screens to pad** saves what one or several screens show into a DJ pad. **＃ Identify screens** puts a number on every open screen. Video wall settings start at 1 × 1.
**Stage and 3D**
- **3D is editable:** pick, drag and Shift-drag lights and walls, type positions, heights, turn, fixed aim (direction and tilt from straight down), beam length and width, wall size and height. The 3D view no longer mirrors the stage left to right. Lights with a fixed aim are drawn that way in the Stage.
**Network**
- **Art-Net and sACN input** (desktop app; the single html file receives Art-Net through bridge.py or bridge.js, which now listen too), with merge modes and a universe offset. Your own output is not heard back.
- **Unlimited universes:** type any number from 1 to 1024 in Settings and restart.
- **Network lasers:** a Network laser fixture with a point-stream engine (patterns, blanking, corner dwell, picture size, colour limits, invert and swap, size limits, no-laser zone), an **arming switch that is off at every start**, Stop now, and an **Ether Dream** driver. A driver interface lets plugins add LaserCube, Helios, IDN and others.
**Plugins**
- New `LX` calls (`onFrame`, `storage`, `setChannel`, `pads`, `pressPad`, `registerLaserDriver`, `universes`), a `requires` field, `PLUGIN-DEVELOPER-GUIDE.md` and three example plugins.
**Other**
- The Interface size slider goes down to 30%. OpenRGB checked against a simulated server (handshake, device list, colour updates).
**Tested:** Linux build under xvfb / Chrome DevTools only: the card layouts (screenshots), Expanded/Compact per card, automatic pixel count on a 1280 × 800 picture (32 × 20) and manual counts, all ten shapes, brightness following sound, screen presets applied from a pad, the identify overlay, 40 universes saved and restored with fixtures in universe 31, Art-Net (universes 1 and 3) and sACN (universe 5) received from real UDP packets in both merge modes, Art-Net received by both bridge programs, OpenRGB against a simulated server, 3D dragging, Shift-dragging and aim, a network laser against a simulated Ether Dream (prepare, data, begin at 30000 points per second, stop) with the no-laser zone leaving no lit point inside it, and the three example plugins. **Not tested:** any real laser, Ether Dream, OpenRGB hardware, Art-Net or sACN from real consoles, monitors, Windows, macOS. **Not built:** LaserCube, Helios and IDN drivers, Ableton Link.

## 2.0.0 - 23 Nov 2026 (plugins)
**Plugins**
- New **Plugins** page in Settings and a plugin interface (`register`, `api`) for your own .js plugins. Built in: **3D stage view** (3D tab in Stage), **Colour schemes** (including a Light scheme and accent colours) and **Laser pro** (invert/swap/limit X and Y, no-laser zone, colour maximums, heads, channel map export/import).
**Stage**
- **DMX 512** is now a sub-tab of Stage (with **Stage** and **3D**), no longer in Fixtures.
- Lights with a direction (moving heads, lasers, screens, or any light with an angle limit) show their colour **in the beam** with **no ring**. **Beam length** per light (metres, with a stage width), **only shines between two angles** for any light, **walls and boxes** of custom size that cut beams off with shadows, lasers drawn with length and angle from their pattern, size and X position, names that fit their light (two lines, cut off after about 24 characters).
**Other**
- Tabs on **one row** (names shrink instead of wrapping). The preview bar shows **colour only** again. **Faders/page** is a drop-down of presets plus a number box and **★ Save** for your own presets. **Group masters** on the Simple Desk. Deleting a group that has lights asks first and has a box to delete the lights too (otherwise they move to Not in a group). The **Interface size** slider hides while fit-to-window is on.
**Tested:** Linux build under xvfb / Chrome DevTools only: one-row tabs at 1500, 1000 and 700 px, the DMX 512 sub-tab, presets, the group-delete popup, the slider hiding, the Stage drawing with beams, angle limits, a wall shadow, a laser and name fitting (screenshots), the 3D tab, the three plugins and an example plugin file, the Laser pro effect on DMX bytes (invert, limits, colour cap, blanking), group masters, and a re-run of the 1.16.0 scene, laser and screen tests. **Not tested:** any hardware, Windows, a real laser or projector, other people's plugin files. **Not built:** Ableton Link, network laser protocols (LaserCube, Ether Dream, Helios, IDN), laser points-per-second and blanking delay, beams cut by walls in the 3D view, the Light scheme for every corner of the app.

## 1.16.0 - 22 Nov 2026
**Chase generator: scenes and layers**
- Say which lights you mean: *"make the tops red and the floor pars on the right strobing green and the lasers sweeping scissors on a neon colour fade at 140 BPM, then when the drop hits ... then after the drop ..."*. Each layer picks its lights by name, group, kind (pars, moving heads, a spotlight, blinders, lasers, screens), side (left/right) or row (tops/floor) of the Stage, or *the stage / every other fixture*, and has its own colours, strobe, tempo, movement, laser pattern and screen mode. Scenes change on *then*, *when the drop hits* (heard in the music) and *after the drop*, or with the new ◀ ▶ buttons. The Scenes panel shows what every layer picked. Lights a scene does not mention stay dark. Pads store the scenes with the look.
**Lasers**
- New laser channel roles for custom profiles, five generic laser profiles, a **Laser settings** panel on the fixture card (control-mode value, maximum power, test pattern, value of each of 16 patterns), and DMX output of pattern, size, X/Y sweep, rotation, speed and colour from the show. Any screen can be a laser: **Laser (projector)** draws beams and shapes.
**Screens**
- **Real size** (cm, m, in, ft): the Stage draws screens in proportion. **Chase cells**: a screen split into virtual fixtures driven by the chase or scene (the generator understands *split the screen into 8 virtual fixtures*). **Video wall**: screens with the same wall name, grid and position show one big picture (also **Make video wall** from ticked screens).
**Audio**
- Any number of extra inputs with level, mute and **Send to speakers**, an output chooser and volume; *Computer sound* as an input. Guide for using a phone as a Bluetooth speaker.
**Interfaces**
- Per-interface BREAK length, mark after break, RTS line and channels per frame.
**Other**
- The preview bar draws a moving head as a wedge toward its pan. Stage rotation, laser, size, wall and cell settings are now saved with the fixtures (rotation was not saved in 1.15.0).
**Tested:** Linux build under xvfb / Chrome DevTools only: both example prompts parse into the scenes above and map to the right lights, scene changes, DMX laser bytes for a 14-channel profile, the projector laser and the screen drawing, wall tiling (a gradient runs across four tiles), chase cells, interface settings, adding and removing audio inputs, and saving of the new fixture fields. **Not tested:** real lasers or projectors, several monitors, a phone over Bluetooth, real audio devices, the drop detection with real music, or any hardware. **Known limits:** the generic laser profiles are not any maker's manual; the stage beam length is a guide; the app cannot turn on Bluetooth audio receiving; sACN priority is not adjustable.

## 1.15.0 - 21 Nov 2026
**Fixtures tab**
- The word "Drag" is gone: just the ⠿ dots (or grab the card anywhere with a mouse). The **Main** button is gone; a fixture set to opposite shows an **◐ Opposite** tag (click to make it normal).
- **▤ Compact / ▥ Expanded:** compact cards show picture and name; **▾** opens all settings of one fixture. Cards and the group settings are smaller.
- Tick several fixtures: **Remove from groups** and **Unpatch (delete)**. An empty group can now be deleted even when no fixture is patched (the board used to show only "Nothing patched yet"), and empty groups are deleted without a question.
- The "follow brightness" tick-box in the pixel-matrix settings now wraps inside its box.
- **Groups move too:** Mirror groups turn the pan of moving heads around, Opposite groups turn pan and tilt around (colour behaved this way already).
**Simple Desk**
- **Universe** selector and a **Faders/page** slider (4 to 512): faders shrink so all of them fit without scrolling. Labels read "U3 · Ch 1-32".
**Stage**
- **Auto-groups:** new **Automatic** (by names, then positions) and **Clusters by position** with a number you type.
- Adjustable **Grid** (default 40 x 20, e.g. 80 x 40), **multi-select** (box, Shift/Ctrl-click, Select all, **Group selected**), **Rotate**, a **beam** in the direction of moving heads and screens, and lit lights take their colour as background.
**DJ Pads**
- New **Edit banks** bar (+ Bank, - Bank, Rename, Pads/bank, Reset rig); **+ Add pad** moved into Edit pads. **Unlimited choke groups** (**＋ New**).
**Settings**
- Panel opens wide by default. **Look** and **Feel** are two choices (four combinations) and the chunky touch sliders are back with the touch look.
**Bluetooth strip:** after Blackout the black frame is now repeated for about 3 seconds, in case one packet is lost while a strobe is running.
**Tested:** in the Linux build under xvfb / Chrome DevTools only: Fixtures tab actions, Desk fit at 32, 96 and 512 faders, Stage box-select, drag, rotate, grid and both auto-group modes, pad banks, choke groups 7 and 12, the four Look/Feel combinations, group movement mirror/opposite values, and a simulated Bluetooth strip (strobe then Blackout always ends black). **Not tested on your hardware or on Windows.** The strobe-then-Blackout fault could not be reproduced in the simulation, so that change is a precaution and needs your check on the strip.
**Not in this version yet:** Show-tab beam direction, chase generator upgrades (all chase features, natural-language scenes, stage and screens), lasers and projector-as-laser, multi-display video wall and real-world screen size, several audio inputs and Bluetooth-speaker passthrough, per-interface DMX settings, a compact view on the Stage.

## 1.14.0 - 17 Nov 2026
**Pixel-matrix screens**
- New screen type **Pixel matrix** (Shows > Pixel matrix): a grid of glowing pixels, 2 to 128 columns by 2 to 64 rows, round or square with an adjustable gap. Patterns: rainbow, plasma, scanning bar, sparkle, digital rain, fire, checkerboard, ripples, colour wash. Shapes (circle, ring, square, diamond, triangle, heart, star, cross, arrow) that pulse, grow, spin, bounce or stay still. **Picture to pixel grid** (fit, fill, scroll sideways, scroll up) and scrolling text. Colour from the pattern, the fixture colour or both; brightness and speed.
- Optional **DMX pixel output**: the pixels are also sent as RGB channels from an address you choose (rows from the top left, optional zig-zag, optional 170 pixels per universe) for real LED matrices. Blackout and the pad fade apply to it.
**Cloud sync and Art-Net**
- **Cloud sync (GitHub Gist)** in Settings > Strobe, AI & backup: upload your settings to a private Gist and load them on another computer, with optional automatic upload and a start-up check for a newer copy. The token is kept only on that computer, never in backups or the cloud copy; big items (song library) can be left out to stay under GitHub's size limit.
- **Art-Net bridge over WebSockets** (html version): the browser keeps one WebSocket open to the helper instead of one HTTP request per frame. bridge.py (stdlib only) and bridge.js both speak WebSocket and HTTP, so old and new files work together; the page falls back to HTTP by itself and reconnects.
**Tested:** every matrix pattern and shape draws, a picture becomes the right pixel colours, text and DMX output (including 170 per universe) work; both bridges answered WebSocket frames (small, odd, 300 byte and ping) and legacy HTTP with correct Art-Net packets in the Linux test; the browser client streamed, fell back and reconnected; cloud sync was exercised against a simulated GitHub (private Gist, update, truncated download, error messages, token never in the copy). **Not tested against the real GitHub or on Windows.**

## 1.13.0 - 17 Nov 2026
**Stage and chase**
- **Spread order** in Chase Manager: patch order, or follow the positions of your lights on the Stage tab (left to right, right to left, back to front, front to back, centre outwards, outside inwards), so colours travel across the stage.
- **Auto-groups...** on the Stage tab: make groups from where the lights stand (left | right, back | front, columns, rows, corners, inner | outer, or automatic clusters) and choose how they act together (independent, mirror, alternate, opposite); optionally set the spread order to match.
**Audio and Show**
- **Second audio input:** mix another input (for example the room microphone) into the same analysis as the first source, with its own level.
- **Smooth meters:** band meters, threshold lines, VU bars and spectrum now run on their own frame loop at the screen's rate with fast attack and slower fall (about 51 frames per second measured in the test) instead of stepping with the DMX and interface rates.
- **Ambient channel** in the Show tab: a looping audio or video file under the show with fade, volume, a lower level while a song plays, "while the show plays / always" and a test button.
**Tested in the Linux build:** auto-groups (left/right, front/back opposite, k-means), spread order ranks and colours, second input with Chromium fake devices, meter frame rate, ambient channel (fade, always mode, test, persistence). Not tested with a real microphone or on Windows.

## 1.12.0 - 16 Nov 2026
**DJ Pads**
- **Several choke groups per pad:** a pad can be in any of the groups 1 to 4 (tap the numbered squares in Customize pads, or use Choke groups and tap pads). Switching it on switches off every pad that shares any of its groups. Pads from 1.7 to 1.11 keep their single group.
- **Named banks:** double-click a bank button (or ✎ Edit pads > ✎ Rename bank) to name it. Default names: **A Colours & effects, B More colours, C Moving heads**.
- **New defaults:** bank A now holds all the colours (28 named colours next to blackout, white, strobes and the chases), bank B is a 32-hue rainbow and bank C holds every moving-head control in 32 pads (8 patterns in normal, fast, slow and wide versions, plus Heads centre). Existing pad sets just gain the missing moving-head pads.
- **Reset rig** now resets all three banks (it only did A and B), the bank names and the pads-per-bank layout.
- **Import and export pads:** ⬆ Export pads (ticked pads, a bank or everything) and ⬇ Import pads in the Edit pads bar. Imported pads get new ids, so nothing is overwritten.
- **Touch:** a swipe up or down scrolls the page and no longer presses pads. A finger or pen press fires after a split second of resting or on a tap; the mouse is instant.
**Settings**
- **Number of DMX universes** (1 to 8, default 4) under the interface list: limits the universe lists, the DMX map and the Stage lists; universes in use are always kept.
- **Look & size:** the old Automatic / Touch / Mouse choice is gone. **Buttons and sliders** (Bigger or Compact, with a hint which suits touch and mouse) and **Look** (Touch look or Mouse look) are now two separate choices, so you can have the touch look at the mouse size or the mouse look at touch size. Your old choice carried over as the size; the default is compact with the touch look.
**Tested in the Linux build:** multi-group choke matrix, default pads (96, three banks), bank rename, Reset rig, export and import round trip, tap / quick tap / swipe with emulated touch, universe count, size and look classes. Not tested on a real touch screen or on Windows.

## 1.11.0 - 16 Nov 2026
**Fixtures tab redesigned again (your feedback on 1.9.0)**
- **No more separate editor and list.** Every group is a section and every fixture is a **card in a grid** inside it, with **everything editable right on the card**: name, picture, colour, DMX address, group, master dimmer, clone, find (hold ◎), delete, moving-head Follows, and the full screen settings for screens. Nothing to open first.
- **Bigger pictures:** the icon or photo box on every card is larger (48 px, 54 px in touch size) and the picture fills it.
- **Touch drag and drop works:** press the **⠿ Drag** handle on a card and drag it onto a group (the handle was not receiving touch moves before because of how it was drawn). With a mouse you can also grab the top rows of a card. **⇢ Move** on every card opens a group menu as a second way that always works. Tick several cards to move them together.
- Touching a card outlines its channels in the **DMX 512 map** and switches the map to its universe. The map sits under the groups and can be folded.
- Group sections are full width, one under the other, so the cards have room.
**Tested in the Linux build (real mouse and emulated touch events):** inline address editing, mouse drag from the card header onto a group, touch drag by the handle onto a group, DMX map outline, screen cards. Not tested on a real touch screen or on Windows.
**Still on your list:** multiple choke groups per pad, named pad banks with new defaults and a full Reset rig, importing/exporting pads, touch scrolling that ignores swipes on pads, number of DMX universes, Look & size choices, stage groups that travel colours, pixel-matrix screens, second audio input, ambient channel, cloud sync. Ableton Link is not built in.

## 1.10.0 - 16 Nov 2026
**Fixes for what you found in 1.9.0**
- **RGB lights in a group with dimmer fixtures (the virtual master dimmer problem):** a group used to copy the first fixture's channel values by name, so a light without a Dimmer channel (RGB, a Bluetooth strip) never got the brightness of a first fixture that had one, and its preview, master dimmer and real output stayed at full. Now every fixture of a group shows the **look** of the group's first fixture, written through its own channels, so brightness reaches every light and the master dimmer works on all of them. Checked in the app: an RGB light in a group led by a dimmer fixture follows its dimmer exactly, and its master dimmer at 50% halves the output.
- **Groups that follow each other:** two groups set to Mirror now show exactly the same colour on every fixture, and Opposite shows the opposite colour (green against magenta in the test). The Spread slider no longer separates groups that follow each other; other groups still use it.
- **Blackout and Bluetooth strobe:** the strip kept flashing during a blackout (or "blackout on no audio") because its strobe helper still believed the look wanted a strobe. Blackout now stops it. (Not tested on your strip.)
- **💡 Find** now shows the fixture white even over Blackout and the silence blackout.
- **Settings:** the tab contents no longer look cut off at the top; the tabs have a clearer look.
- **About:** the "engine number" now shows the Electron version, not LightOSX's own.
- **Pads:** the "+AI" button in the corner of the pads is gone.
**Stage**
- Lights now sit on a background of the colour they are putting out. **Screens show up on the stage** (as a small monitor with their colour). New **View size** slider shrinks the whole stage picture for small screens; the old Size slider is called **Icon size**.
**Look**
- **DMX 512 map** is about twice as dense (44 columns where there were 22).
- **Developer mode** (Settings > Look & size): the DMX statistics bar at the bottom and the FPS / Loop numbers in the top bar only show when it is on (off by default).
- **Fit the app to the window** is on by default (you can still switch it off).
**Audio**
- A note in the Audio tab and in the error message explains the Rekordbox "device in use" error: choose a different Windows sound output than your DJ controller's sound card (Ctrl+Win+V).
**User guide**
- New **USER-GUIDE.md** in every package explains every feature and the hidden tricks. It is replaced (not added to) with each version; these release notes keep the history.
**Tested in the Linux build:** group mirror and opposite, RGB in a dimmer-led group, find over blackout and silence blackout, developer mode, DMX map columns, stage view size. Not tested on a touch screen, a Bluetooth strip or Windows.
**Still on your list (not in this version):** fixtures as a grid with all editing inside the group and touch drag (the touch drag fix), multiple choke groups per pad, named pad banks with new defaults and a full Reset rig, importing and exporting pads, touch scrolling that ignores swipes, number of DMX universes setting, the Look & size choices (bigger buttons / compact and touch look / mouse look), stage groups that travel colours, pixel-matrix screens, second audio input, ambient channel, cloud sync. Ableton Link is not built in (it needs Ableton's own library and I cannot prove it works).

## 1.9.0 - 15 Nov 2026
**Fixtures and Stage are now two separate tabs**
- **Stage** has its own tab (Shift+3) with everything it had: several stages, universes, background picture, texts, snap, size, auto-arrange. Double-click a light on the stage to jump to it in the Fixtures tab.
- **Fixtures** (Shift+2) is one workspace instead of sub-tabs, all on one screen:
  - **Group board:** every group is a card (plus a card for fixtures not in a group). Each fixture is a tile with its live colour, name, profile and address. **Drag a tile onto a group to move it**, onto **＋ New group** to start a new group, or onto "Not in a group" to take it out. Mouse: grab the tile anywhere. Touch and pen: grab the ⠿ handle (the → button on every tile also opens a "move to group" menu). Tick several tiles first to move them together. A group card can be folded, renamed (click its name), reordered (drag its ⠿), and has **＋ Add** (tick the fixtures that belong) and ✕. The **⚙** on a card opens the group behaviour: Follows (mirror or opposite another group), ½ Alternate, ⇄ Flip, All main, ◀ ▶ order.
  - **Fixture editor** on the right: everything the old editor had (name, icon or photo, address, master dimmer, screen settings, moving-head follow, colour, group, locate, clone, delete). Picking a fixture also switches the DMX map to its universe and outlines its channels.
  - **DMX 512 map** underneath, always in view (fold it away with its title): the same level-bar grid with drag-to-readdress.
  - Also on the board: 💡 hold to flash a fixture, ● / ◐ main or opposite, red "overlap" tags with a one-click fix, ☑ Select all, ⇕ Fold all, search, bulk move or delete.
- The tab row is Simple Desk, Fixtures, Stage, Audio, Chase, DJ Pads, Show, MIDI Control. **Shift+number now goes 1 to 8** in that order (Audio moved from 3 to 4, and so on). The shortcut list in Settings says so.
**Removed**
- The MIDI clock tempo sync from 1.8.0 is gone again (the box in the MIDI tab and its code), as requested. Ableton Link is still not built in.
**Notes**
- Tested in the Linux build with real mouse drags: a fixture dropped on a group moved into it, one dropped on ＋ New group made a new group, selecting a tile opened its editor and outlined it in the DMX map, and the Stage tab opened with the lights on it. Not tested on a touch screen or on Windows.
- Still open: pixel-matrix screens, second audio input, choppy meters, ambient channel in Show, cloud sync, Art-Net over WebSockets.

## 1.8.0 - 15 Nov 2026
**Fixtures tab, redesigned**
- Four big sub-tabs: **🎛 Rig**, **🗂 Groups**, **🎭 Stage**, **🔢 DMX map**, with counts on Rig and Groups. The tab you used last opens next time. Everything from before is still there (add fixtures, screens, custom profiles, search, bulk select, drag onto groups, master dimmer, locate, follow/mirror/opposite, Stage with several stages, DMX map).
- **Groups is its own tab** now: all your groups side by side (order, rename, delete, "Follows", Alternate, Flip, All main, move a fixture in). Clicking a group name in the Rig list jumps there and highlights it; **＋ Group** opens it ready to rename.
- **Live colour:** the little swatch of every fixture in the Rig list shows the colour it is really putting out right now (grey when dark), so you can see at a glance what is on.
- **💡 button on every row:** hold it to flash that fixture white and find which light it is, without opening it.
- **Overlap warning:** fixtures that share DMX channels get a red "overlap" tag and a banner with **Move them to free channels**.
- **☑ Select all** ticks every fixture in the list (or the ones that match your search) for bulk move or delete. The search box and Select all hide on Stage and DMX map.
**Settings in sub-tabs**
- Six tabs instead of one long page: **DMX & interfaces**, **Look & size**, **Strobe, AI & backup**, **Home Assistant**, **This device**, **About & shortcuts**. Typing in "Find a setting…" still searches everything. The last tab is remembered.
**Tempo sync (MIDI clock)**
- MIDI Control tab > **🎚 Tempo sync**: follow a MIDI clock (Ableton Live, other DJ/music software, drum machines) for the chase tempo, optionally from one chosen input, and optionally start/stop the chase with the sender's Play and Stop. In Live: switch on Sync for a MIDI output port (loopMIDI on Windows, IAC on a Mac) and pick that port here.
- **Ableton Link itself is not built in.** Link needs Ableton's own network library, which cannot run in a single offline html and could not be built for all systems here. Live passes the Link tempo on as MIDI clock, so it works through that.
**Small**
- The top tab row is a little narrower again so all seven tabs fit on a normal screen.
- Tested in the Linux build: Settings tabs and search, the four Fixtures sub-tabs, Groups jumps, overlap detect and fix, live swatch colour, and tempo sync with simulated clock (128 and 100 BPM followed, Play starts, Stop stops, other inputs ignored). Not tried with Ableton, a real MIDI port, or on Windows.

## 1.7.0 - 15 Nov 2026
**DJ Pads**
- **Choke groups.** Every pad can be put in choke group 1, 2, 3 or 4 (or None): in DJ Pads press **✎ Edit pads**, then **🎨 Customize pads** (tap a pad, pick "Choke group") or **🔗 Choke groups** (pick a group number, then tap all the pads that belong to it; pick None to take pads out). Switching on a pad switches off every other pad in its group, for Hold and Latch pads alike, from mouse, touch, keys, MIDI and the Home Assistant API. Releasing a Hold pad never brings back a pad it choked. Pads in no group, or in another group, layer as before. It works across banks, Show pads cannot be grouped, and the groups are saved with the pads in the settings file. Groups A-D from 1.6.0 became groups 1-4.
- **Edit pads.** Customize pads, Resize pads, Hold/Latch, Choke groups and Delete pads now sit behind one **✎ Edit pads** button, so nothing can be changed by accident while you play. Closing it switches any edit mode off.
- **Fade time.** New **Fade** slider (0.0 to 5.0 s) next to the pad columns: a Latch colour or scene pad crossfades the lights when you switch it on or off, instead of snapping. Hold pads, macros and Blackout always snap. Saved in the settings.
- Tested in the Linux build: choke matrix with Hold and Latch pads (including release of a Hold pad and layering), 1.6.0 groups migrating to 1-4 after a restart, Edit pads closing edit modes, and the fade ramp measured on the DMX output (about 1 s smooth rise and fall, instant with Fade at 0). Not tried with a MIDI controller or on Windows.

## 1.6.1 - 15 Nov 2026
**Fixes**
- Pad and transport shortcuts (pad keys 1-8 / Q-I / A-K / Z-comma, [ ], =, backslash, Space, Delete, Shift+number, the Show keys) are now ignored whenever you are typing in a box, a drop-down or an editable text, including while an input method is composing. Checked in the app: the same keys do nothing inside an input, while pad keys still work outside.
- Hold / Latch wording is the same everywhere (DJ Pads, MIDI help text, pad tooltips and messages, Home Assistant docs). The Home Assistant API now also accepts the action **latch** (flip on or off); the older word **toggle** still works.
- The DMX frame clock of the single-file html was checked: it already runs on an inline Web Worker timer, so browsers do not throttle it while another program is in front (nothing needed changing; not tested in a real background browser tab).

## 1.6.0 - 14 Nov 2026
**New**
- **Pad groups ("only one pad on at a time").** DJ Pads > **🔗 Pad groups**: pick a group letter (A to H), then tap the pads that belong to it (tap again to take a pad out). When you switch on a pad of a group, the other pads of that group switch off. It works the same for mouse, touch, keyboard keys, MIDI and the Home Assistant API. Grouped pads show a coloured letter badge in the corner. Pads in no group behave as before, and a pad can only be in one group. "Empty this group" and "Remove all groups" are in the same panel. Show pads cannot be grouped (they fire once). Groups are saved with the pads.
- Tested in the Linux build with real clicks: three pads put in group A, switching each one on switched the previous one off, and a pad outside the group stayed on. Not tried with a MIDI controller.
- Not in this version (still open): pixel-matrix screens, second audio input, ambient channel in Show, cloud sync, Fixtures sub-tab redesign, choppy audio meters.

## 1.5.3 - 14 Nov 2026
**New**
- **Virtual dimmers page on the Simple Desk.** Fixtures without a dimmer channel (RGB, RGBW...) get a fader each on a new last desk page, "☀ Virtual dimmers" (pick it in the page list). It is the same master dimmer as in the Fixtures tab. Drag it, or map it to a MIDI fader with MIDI learn like any desk fader (it shows as "Virtual dimmer: name"). The lit part of the fader shows the live brightness of the fixture, so it moves with chases and audio like the other dimmer faders. Double-click the label to switch the dimmer off (100%).
- **Import progress.** Importing a settings file now shows a "Importing settings..." window with steps, and after the restart a "Loading your imported settings..." window stays until the app is ready, so it no longer looks frozen.
**Notes**
- The master dimmer itself was tested in the app: dragging the slider changes the output, and it caps the brightness while a chase plays (unless the "let looks take over" box is ticked). If an RGB fixture still ignores it, tell me which fixture and what is driving it (chase, pad, audio, Show).
- Not tested on real hardware, and MIDI learn for the new faders was not tried with a real controller.

## 1.5.2 - 13 Nov 2026
**Fix**
- "Audio error: Could not start video source" when pressing Capture System Audio or Capture App/Window (desktop app). The capture needs a video source only to switch the system sound on, and the video is thrown away at once. The app now uses LightOSX's own window as that source (the one that worked for you), and the screen as the second try; Capture App/Window falls back to the same path if the source you picked cannot start. The log (LightOSX-log.txt) shows a line "capture source: ..." for each try.
- Linux: a second, separate fault is fixed too: the capture request sent an invalid audio setting on Linux and was refused. The list of capture sources is also asked again once if it comes back empty.
- Not tested on Windows hardware: I could only check the new code path on Linux. If the error still appears, send LightOSX-log.txt.

## 1.5.1 - 13 Nov 2026
**Fixes**
- Tab row (Simple Desk, Fixtures & Patch, Audio, Chase, DJ Pads, Show, MIDI) is taller and bigger again; the 1.5.0 slim version was too small.
- Audio reactions: the reaction you choose for each frequency band is now remembered separately from the temporary reactions that pads, scenes and chases set. Before, a pad or chase could overwrite the band reactions and the overwritten ones were what got saved.
- Screen windows (desktop app): a screen opens full screen on the display you chose for it. If none is chosen (or the chosen one is not connected) it opens on the display where the mouse pointer is.
- Start-up: a MIDI controller that reports its current knob or switch positions right after it connects no longer presses pads (this was the most likely reason Blackout and the purple pad were on at start-up). The first reading of each mapped control within 4 seconds after MIDI connects is only noted, never treated as a press.
- Not tested on real hardware: the start-up fix could not be reproduced without your controller, so please tell me if Blackout or the purple pad still turn on by themselves (and send LightOSX-log.txt plus the MIDI monitor line).
- Still open from this round (not done in 1.5.1): the virtual master dimmer of RGB fixtures, the Fixtures sub-tab redesign, pixel-matrix screens, second audio input, ambient channel in Show, cloud sync, choppy audio meters and the app-capture freeze.

## 1.5.0 - 10 Nov 2026
**Faster and lighter**
- The lights' timing loop no longer burns processor time while waiting for the next frame (desktop app). Measured idle processor use of the window roughly halved.
- The screen is redrawn 30 times per second instead of every monitor refresh (60-144), the status numbers update twice a second and only when they change, and the DMX grid is only drawn while you are looking at it. New setting: **Interface refresh** (Smooth 60 / Balanced 30 / Power saver 20 with animations off).
- Settings panel scrolls without repainting the whole page.
- Saving a large song library is lazy (it no longer re-saves after every song), long lists show only a part of the library.
**Strobe**
- Strobe is back to the true Hz you set (default **Exact Hz**). The "Even beat" style rounds the speed to whole frames, which made fast strobes run faster than set; it is still available as an option.
**Fixes**
- Audio reactions per band are saved at once and again when you close the app.
- Shift+number always switches tabs. The pad mode (latch/hold) is changed with Alt+pad key or Shift+click, never with a Shift+number any more.
- Group editing: the handle to change the order of groups is at the far left of the group box.
- Tab row is slimmer.
- Screen fixtures: the option check boxes are separate pills and no longer look like part of the Output Hz box.
- The Flash and Tap Strobe buttons in the top bar were removed.
**Stage**
- Dragging a light follows the mouse all the time.
- Each light shows the icon or photo chosen in the Rig, its name and its live colour.
- Several stages, each with its own universes (one or more, or all, and several stages may share a universe).
- Upload your own picture as the stage background (per stage). Text labels can be added, moved, edited and removed.
**Home Assistant and network control** (desktop app)
- Settings > Home Assistant & network control: a small local web API with a secret key. Press pads, black out, start or stop the chase, set the master and send a scene prompt. One button copies a ready-made Home Assistant YAML.
**Versions**
- The Windows file properties and the macOS app now say 1.5.0 instead of the engine number. This file now holds all release notes.

## 1.4.0 - 9 Nov 2026
- Fixtures tab redesigned a third time: every fixture has a group button (one tap menu), each group has "Add" with a checklist, rows can be dragged onto a group, a Stage view, and moving heads can follow another head (same, mirrored, flipped, opposite).
- Settings regrouped (DMX first; Strobe + AI generator + backup combined; About + App + Shortcuts combined); Touch / Mouse / Automatic control sizing; top bar buttons stay together.
- Audio bands can press a pad; noise gate that learns the room; grand master flash and tap strobe (removed again in 1.5.0); one clock per frame for movement and fades.
- MIDI: monitor shows the device and result, warns about mappings whose control no longer exists, "Rescan & enable all inputs".
- USB DMX: identical interfaces are told apart by serial number or USB port, never guessed; "Identify" button flashes an interface white.
- Bluetooth: Web Bluetooth switched on for Linux; at startup the strip used last time (same name) is reconnected automatically.
- Show: "Repeats: step up each time" makes second drops bigger. Much faster with thousands of songs.

## 1.3.0 - 6 Nov 2026
- Desk "Snapshot to Pad": save the fader positions into a pad; pressing the pad moves all faders back.
- Moving-head patterns (circle, square, triangle, figure 8, diamond, left-right, up-down, random) as pads, chase panel and per-step settings; Show lane "Moving heads"; chase generator understands movement words.
- Per-step "arrives with fade" in chases; Show clips with intensity and fade-in; colour popup with checkboxes; Show generator options for colour fade and intensity.
- Fixed the Show scroll loop (playhead lost then jumping), pinned tab row on by default, MIDI list shows the device, touch-friendly Rig.

## 1.2.0 - 5 Nov 2026
- Linux: fixed the AppImage that could never start, modern AppImage runtime, portable folder with launcher and README.
- Fixtures tab "Rig" (list and editor), Show colour option, version shown in Settings, first queue song reopens after restart.
- (4 Nov) Part detection rework (breaks before drops, beat-accurate boundaries, tempo changes), Show wheel scroll and zoom, Play now, new timeline without audio, pinned bars, fit-to-window sizing, MIDI start-up choice, SVG transport icons.
- (4 Nov) Local AI model for the scene generator, audio auto-thresholds, master dimmer fix, Show blackouts and "every song" regenerate.

## 1.1.0 - 18 Oct to 2 Nov 2026
- DMX: Open DMX refresh rate setting, helper process for serial output, Enttec fixes, LightOSX-log.txt, Art-Net and sACN (desktop), multi-universe, BLE LED strips with strobe hardening.
- Audio: system and app capture, auto-level and beat detection, band reactions, live song-structure tracker.
- Show: Rekordbox-style timeline with analysis, library and queue, long tracks in pieces, saved file paths, pad actions.
- Screens (virtual video fixtures): colour, bars, image, text, video, gradient, strobe, clone, fit modes, display matching.
- Scene generator (offline language engine), pad customisation, fixture icon picker, groups, per-fixture master dimmer, strobe rewritten with exact Hz and Even beat styles, vertical tabs, Ctrl+W on screen windows.

## 1.0.0 - October 2026
- First single-file web app with DMX output, fixtures, chase generator, DJ pads, simple desk, audio detection and MIDI mapping, plus the first desktop (Electron) builds for Windows, macOS and Linux.
