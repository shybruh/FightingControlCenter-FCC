# Changelog

## Unreleased

### Fixed
- **AJAZZ AK980 MAX: the profile's lighting survives a power cycle.** The keyboard goes back to static red whenever it
  loses power, and FCC saved that red into the active profile on the next connect. It now keeps the profile's lighting
  and puts it back on the keyboard. Lighting changed with the Fn keys while FCC is closed is replaced as well.
  Thanks to angga-syah.

## 0.3.15

### New
- **VGN Neon68 Extreme** (`391d:2001`), untested: a RongYuan board under VGN's own USB id. Its key layout and settings
  come from VGN's own driver, as MonsGeek's doesn't list it. Opens read-only until *Allow changes*.
- **9 more RongYuan boards** from MonsGeek's current driver, untested: Akko 5087B V2 HE and MOD007 V5 HE, AJAZZ ALUX60,
  MonsGeek FUN60 PRO ISO, GM870Pro, FL·ESPORTS K239 US, Nyf HE 82K and VK MAG75 Lite.

### Fixed
- **Mice no longer show up as unsupported keyboards.** A gaming mouse whose name doesn't say "mouse" (its macro buttons
  make it look like a keyboard too) was offered on the start screen and in Keyboard not supported?. FCC now spots a
  mouse by its first USB interface.

## 0.3.14

### New
- **Log files.** Everything Diagnostics shows is also written to a file per day (the last 7 days kept), so what
  happened to the keyboard can be looked up after FCC was closed. Diagnostics → Log files opens the folder.
- **Restore a backup.** The backups FCC takes when the keyboard connects are listed on the Keyboard page; Restore adds
  one as a profile and switches to it. They're now the last five *different* states of the keyboard, so reconnecting
  never pushes out the one worth having.
- **Recalibrate from scratch** (Live key travel, Fighting68 and other Sonix boards): clears every key's calibration, then
  calibrates. Fixes keys that lose their actuation point (Space not pressing) until the keyboard is replugged: the
  firmware only re-zeroes a key's travel when it rests within 8 sensor counts of its calibrated rest point, and
  calibrating again can only ever raise that point, so keys drift away from it over time. Clearing first resets it.
- **Live key travel warns about keys resting below their rest point**, the ones that can lose their actuation point.

### Fixes
- **The log files no longer fill up with live-travel packets** (a few seconds of them reached the 5 MB daily limit).
- **A reset board's actuation shows 1.50 mm**, what the firmware really uses for an empty rapid-trigger table (0.3.13
  said 1.20 mm, the official driver's default for new values).

## 0.3.13

### New
- **Razer Huntsman V2: key remapping** (experimental). Remap any key to another key or a modifier combo on the Keymap
  page; reset puts it back. It's saved on the keyboard, the way Razer Synapse saves it (worked out from a Synapse capture
  a tester made). Media keys, mouse buttons and macros aren't offered yet.
- **Live key travel shows which keys are calibrated** (Fighting68 and other Sonix boards): green keys have a
  calibration, red ones don't, with a count and what to do. An uncalibrated key counts half a press as a full one, so its
  actuation and rapid trigger come far too early: that's the "keys feel calibrated to a half press" problem.

### Fixes
- **A keyboard that was reset no longer wipes your profile.** When the board comes back with factory settings (its own
  Fn + Backspace reset, a firmware update), FCC used to take those over into the active profile. It now keeps the profile
  as a copy (“… (before keyboard reset)”) and says so, with buttons to put your settings back and to recalibrate (a
  reset erases the calibration too).
- **A reset board's actuation shows its real default** (1.20 mm on the Fighting68) instead of 0.00 mm.
- **Key colours on the keyboard pictures are true to the colour picked**: they were mixed in a way that bent the hue
  towards the theme's grey (green showed as brown in Live key travel, and per-key lighting was slightly off).
- Reconnecting a board that didn't change no longer pushes older backups out of the five FCC keeps.

## 0.3.12

### Fixes
- **Sonix boards (Fighting68 …): replies are matched by offset too.** A late reply after a retry could be taken for the
  next chunk's, shifting a whole region (e.g. the rapid-trigger table) by one chunk, which then got saved to the profile.
- **A damaged profile is refused before anything is written**, instead of stopping halfway through a profile switch
  with some regions new, some old and nothing committed.
- **Quitting and updating finish keyboard writes first**, so a region is never left half written.
- **Factory reset keeps your settings** as a copy of the active profile (“… (before reset)”).
- **Sliders**: on a mixed selection, setting the value shown now applies it to every selected key. Edits that change
  nothing aren't sent to the keyboard (no extra writes or flash commits).
- **A broken page or a damaged settings file can't take the app down**: a page that fails shows a message (the rest
  keeps working), and saved profiles, game rules, hotkeys and presets are checked when loaded.
- Disconnect always lets go of the keyboard, even when closing it fails; the sidebar highlight lines up in compact mode.

## 0.3.11

### Fixes
- **Keys dying, repeating or actuating wrong after a while (Fighting68 and other Sonix boards).** Live key travel runs
  the keyboard in calibration mode, where it streams thousands of reports a second and re-learns every key's rest and
  bottom-out from each press. It could stay on: with FCC closed to the tray while live travel ran, or after quitting
  FCC during it. Now live travel stops when FCC is hidden or after 2 minutes without a key moving, quitting FCC ends
  calibration first, and a calibration stream FCC didn't start (left by an earlier session or a crash) is stopped as
  soon as FCC sees it. Replugging the keyboard no longer resumes live travel (it put the fresh board straight back
  into calibration mode).

## 0.3.10

### New
- **Tray panel**: click the tray icon for a small panel in FCC's look (your theme and accent): switch profiles, step
  through effects, set brightness and turn the lights on or off without opening the window. Right-click still shows
  the menu; double-click opens FCC.
- **Lights off at night** (Lighting → *Off at night*): pick two times and the lights go off in between, every night
  while FCC runs. Like the tray's switch, it doesn't touch your profile: the lighting comes back exactly as it was.
- **Pick your look** in the intro: theme and accent colour on first run.

### Fixes
- The on-screen popup and the tray panel had a hidden Windows frame (it could show as a title bar); they're frameless
  now.

## 0.3.9

### New
- **Themes** (Settings → Appearance): Dark, Light, OLED (true black), Midnight, Mocha, Matcha and Sakura, or System to
  follow Windows' light / dark setting as it changes. The window's title bar follows the theme too.
- **Accent colour** on top of any theme: the theme's own, eight presets (drawn brighter on dark themes and deeper on
  light ones, so text on them stays readable) or any colour from the colour picker.
  A custom colour the theme's background would swallow (near-white on Light, near-black on OLED) is shaded just enough
  to stay visible.
- **Compact mode** for laptops (Settings → Appearance → Density): smaller text, spacing and keys, so a page fits a
  1366 × 768 screen without scrolling. *Auto*, the default, uses it whenever the window is small.

## 0.3.8

### Changed
- **Key test** left the sidebar: it's a check, not a setting. Open it from the keyboard menu in the top bar (**Test keys**).
- **Paste share code** and **Import file** moved into the **+** next to Profiles, with New profile.
- **The keyboard's name in the top bar is a menu**: Test keys, Re-read from keyboard and Disconnect. The Keyboard
  page keeps its settings, the backup and the report.
- **Factory reset** is a button at the end of the Device card (still asking first) instead of a Danger zone card.
- **Quieter empty pages**: Macros shows one *Record a macro* card until there's a macro, Advanced only lists the
  profile's advanced keys once there are some, and game profiles show their options once a game is added.

### Fixes
- **Small memory leaks fixed.** Unplugging a keyboard left its connection's listeners behind (one set per unplug), and
  a board that kept failing to load leaked one connection per auto-connect retry (every 2 s). Each connection is now
  closed properly whichever way it ends.

## 0.3.7

### Keyboards
- **AJAZZ AK820 MAX HE** (`0c45:8033`) is **verified**: rapid trigger, lighting and the rest confirmed on real hardware.

### Fixes
- **Pasting share codes** works the way codes get sent: in backticks or a Discord code block, in quotes, inside a
  message, with a full stop after, split over lines or with invisible characters. A code cut short says so, and a
  profile file pasted by mistake points to *Import profile*.

### Changed
- **Tidier pages.** *Settings* is now the app's own settings, at the foot of the sidebar: start with Windows, close to
  tray, updates, the settings folder, the intro and Diagnostics. The keyboard's options, model, backup and report moved
  to a **Keyboard** page, and hotkeys, game profiles and the switch popup to **Profile switching** (was *Desktop*).

## 0.3.6

### Fixes
- **AULA / LEOBOG and SteelSeries lighting:** colours on the keys now match the screen. Reds came out pink (and other
  mixed colours looked washed out) because LEDs show a small amount of a colour much brighter than a screen does;
  FCC now corrects for that before sending each frame.

## 0.3.5

### New keyboards
- **AULA F75**, **AULA F87 Pro** and **LEOBOG Hi75C Pro** (experimental, desktop app): lighting effects and per-key RGB,
  like the AULA F99. They share one USB id, so the board's answer to FCC's model check decides which one it is.

### Fixes
- The **AULA F99** was taken for a Royal Kludge keyboard (they share a vendor id) and refused with "newer firmware".
  FCC now looks for these boards before Royal Kludge ones, and the Royal Kludge driver never picks one up.

## 0.3.4

### New keyboards
- **AULA F99** (experimental, desktop app): lighting effects and per-key RGB, drawn by FCC and streamed like the
  SteelSeries boards. Other brands' keyboards share its USB id, so FCC first asks the board which model it is and
  leaves any other model alone.

### New
- **Key test** page: press every key and see it turn green as it registers, with a list of keys not pressed yet. It
  also spots **switch chatter** (a key that fires twice within 30 ms of letting go, the cause of double-typed letters).
  Works with every keyboard, including the ones FCC can't show key travel for.
- **What's new**: after an update, FCC shows that version's changes once. *Desktop → Updates → What's new* opens them
  again.
- **Share codes**: *Share code…* in a profile's menu turns its lighting and its actuation / rapid-trigger settings into
  one line of text; *Paste share code* adds one as a new profile. Codes work across keyboards: effects are matched by
  name, settings by key, and everything stays within the board's own limits. The import says what it left out
  (macros, advanced keys and the keymap are never included).
- **12 new lighting designs**: Sakura, Lava, Lagoon, Toxic, Peach, Gold rush, Monochrome, Galaxy, Checker, Candy
  stripes, and gaming layouts for FPS, MOBA and home-row typing.

### Improved
- Starts a little faster, and the on-screen profile popup no longer loads the whole keyboard list (its start-up code
  went from 1.1 MB to 0.2 MB). Pages load separately, in the background right after start.

## 0.3.3

### New keyboards
- **SteelSeries Apex Pro Gen 3** (experimental, desktop app): lighting effects (static, breathing, spectrum, wave) and
  per-key RGB. These boards have no effects of their own, so FCC draws every frame and streams it, like SteelSeries GG;
  effects run while FCC runs (also from the tray). Actuation, rapid trigger and the OLED screen need a USB capture first.

### Fixed
- The welcome tour, the update prompt and "Which keyboard is this?" open at their intended width again (they were
  squeezed into a narrow column).

### Other
- The app and installer name **shybruh** as publisher (Windows' file details and *Settings → Apps*), with the
  copyright and license.

## 0.3.2

### New
- **Request support for your keyboard**: when a keyboard FCC doesn't support yet is plugged in, the start screen says
  so and offers *Request support* (or press *Keyboard not supported?*). Add the brand and model, and FCC opens a GitHub
  issue with the board's USB id and the description it gives of its own USB interfaces, enough to tell which chip it
  uses. Wireless receivers, mice and plain office keyboards are left out, and any board can be hidden.

### Improved
- **Razer underglow**: the BlackWidow V4 / V4 Pro (left and right underglow, V4 Pro wrist rest), Huntsman Elite and
  Huntsman V2 Analog show their extra lights as strips around the keyboard. Paint them like keys; designs and presets
  include them.
- Razer previews of breathing, spectrum and wave follow each model's own pace (the BlackWidow V3 family runs them
  faster than the Huntsman V2).
- Saved lighting presets remember which kind of keyboard they were made on: on another brand the same effect is picked
  by name, or the colours are shown per key, instead of an unrelated effect with the same number.

### Fixed
- The board report dialog is wide enough again (it was squeezed to a narrow column).

## 0.3.1

### New keyboards
- **Razer keyboards** (experimental, desktop app), 19 models: Huntsman V2 / V2 TKL / V2 Analog / V3 Pro / V3 Pro TKL /
  Mini / Elite / Tournament Edition / original, BlackWidow V3 / V3 TKL / V3 Mini / V3 Pro / V4 / V4 Pro / V4 X / V4 75% /
  V4 TKL / Elite. Lighting effects, per-key RGB, brightness and game mode; polling rate (up to 8000 Hz) and keyswitch
  optimisation on the boards that have them. The Huntsman V2's lighting is confirmed on a real board; the rest are
  untested and open read-only until you choose *Allow changes*. Close Razer Synapse while using FCC.
- Razer previews: breathing, spectrum and wave play at the keyboard's own (slower) pace, and wave is shown in rainbow.

### Fixed
- The lighting preview no longer re-renders endlessly on boards whose effects are previewed through a Fighting68
  effect (RongYuan, MCHOSE, Royal Kludge), which could make the app sluggish.
- Demo mode no longer overwrites your real Fighting68 profiles: demo profiles live in memory only.

### Other
- FCC is now licensed under the GNU GPL v3.0 or later.

## 0.3.0

This is the first version that updates itself. Install it once by hand; after that FCC offers new versions on its own.

### New keyboards
- **MCHOSE magnetic boards** (ACE 60 / 68 / 75, JET 75, ZERO 75X, MIX 87 …, 28 models): lighting, per-key RGB,
  keymap, actuation, rapid trigger, mod-tap, toggle, macros and settings, with each board's real layout. Untested so
  far: they open read-only until you choose *Allow changes*.

### New
- **Auto-updates:** the installed app checks GitHub for new versions at startup and every few hours. *Update* in the
  top bar shows what's new and installs it with one click (the download is signature-checked first). Portable copies
  get a link to the new release. *Desktop → App* shows the version and has *Check now*.
- **Settings survive reinstalls:** profiles and settings are saved to `%APPDATA%\Fighting Control Center\settings.json`,
  shared by the installer and portable builds, so reinstalling, updating or deleting a portable copy keeps them.
  *Desktop → Open folder* shows it. The portable zip no longer includes `portable.txt`; add one to keep data beside
  the exe as before.
- **Diagnostics** (connect page → *Not detected? Diagnostics*, or Settings → *Diagnostics*):
  - *Devices*: every HID device and collection the PC sees, the reports each one declares, and whether (and why) FCC
    would use it. *Listen* shows a collection's live input reports. *Copy scan* for sharing.
  - *Log*: a detailed, timestamped log of detection, connecting, reading, writing (every packet) and errors. Copy or
    save it.
- **Game profiles:** choose *While focused* or *While running* (on from launch until the game closes, even when you
  alt-tab), and whether opening FCC counts as leaving the game.

### Fixed
- Game profiles switch back when the game closes, even if nothing else gets focus, and when you alt-tab into FCC. A
  switch missed while the keyboard was reconnecting is applied once it's ready. Games whose process can't be opened
  (some anti-cheat) are recognised too.
- Royal Kludge:
  - A known M75 is picked over other devices that share the Sinowealth USB vendor id.
  - On Windows, settings go to the collection that declares them, sized the way it declares them.
  - Boards whose firmware uses RK's newer protocol now say so on connect instead of failing on every change.
- RongYuan: only listed keyboards are picked up, never a RongYuan mouse or receiver.

## 0.2.0

### New keyboards
- **RongYuan RY5088 boards** (MonsGeek FUN60 / FUN68 / M1 V5 HE, Akko and ~280 more): lighting, per-key RGB, keymap,
  actuation, rapid trigger, DKS, mod-tap, toggle, snap tap, macros, live key travel and keyboard settings. The board
  reports its exact model. Untested so far: they open read-only until you choose *Allow changes*.
- **Royal Kludge M75** family (experimental): keymap, lighting, per-key RGB and sleep timer.

### New
- **Report this keyboard** (Settings and the untested-board banner) opens a prefilled GitHub issue with everything
  needed to verify or fix a board.
- First-run intro, with Skip; replay it from Settings.
- Portable build: unzip and run; with `portable.txt` next to the exe, settings stay in an `FCC-data` folder beside it.
- Pages and options follow what each keyboard supports.

### Fixed
- The connect page no longer flashes up again on a cold start (the keyboard was being opened twice).

## 0.1.0

First release: Fighting68 HE and ~135 Sonix-based HE boards. Rapid trigger, live key travel, lighting with live
preview, remapping, advanced keys, macros, profiles, tray, hotkeys, per-game profiles, on-screen popup.
