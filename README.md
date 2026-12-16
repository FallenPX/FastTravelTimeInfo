# Fast Travel Time Info

An SKSE plugin for Skyrim Special Edition / Anniversary Edition. When you hover the cursor over a location on the world map, the marker's flyout gains two extra lines:

```
Whiterun
Travel time: 3 h 5 min
Arrival: Tirdas, 16:45, 18th of Last Seed
```

The estimate uses your current position, the game's own fast-travel speed setting (`fFastTravelSpeedMult`) and your current **timescale**, so it stays correct at 20, 10, 8, 1 or any other value.

No ESP, no MCM, no SkyUI dependency. It only needs the two frameworks almost every modded setup already has (SKSE Menu Framework is optional, see *Settings*):

- **SKSE64** matching your game version
- **Address Library for SKSE Plugins** (All in one)

## How accurate is it?

Bethesda never published the exact fast-travel formula; UESP notes that the game estimates the time from your movement speed and that the result is rounded. The plugin therefore **learns** the real number from your own game:

1. Before your first fast travel, the time is a starting guess and is shown with a leading `~` (for example `~3 h 5 min`).
2. Each time you fast travel from the map, the game reports how many hours actually passed. The plugin compares that with the distance travelled and adjusts its speed figure.
3. After one trip the `~` disappears. It keeps the last 15 trips and uses the middle value, so one odd trip cannot skew it.

The learned values are saved in `Documents\My Games\Skyrim Special Edition\SKSE\FastTravelTimeInfo_Calibration.txt`. Delete that file to start over (for example after installing a mod that changes fast-travel speed).

Carriage rides are not used for learning.

Some places are separate areas that the game draws on Skyrim's map, such as Fort Dawnguard and the Forgotten Vale. The game measures a trip into or out of them between where both places sit on the map, and so does Fast Travel Time Info. Those estimates are shown as approximate (~) and are never used for learning. Trips into the Forgotten Vale, or within it, show no estimate: the game passes no time going in, whatever the distance. The walled cities, such as Whiterun and Markarth, are built on Skyrim's own coordinates and count as part of it.

## Getting the DLL (no programming needed)

The plugin has to be compiled into `FastTravelTimeInfo.dll`. There are two ways: on your own PC (option A) or on GitHub's machines (option B). Both produce the same `FastTravelTimeInfo-mod.zip`.

### Option A: build on your own PC

**One-time setup** (needs an internet connection and roughly 15 GB of free disk space):

1. **Microsoft C++ build tools.** Go to <https://visualstudio.microsoft.com/downloads/>, scroll to *Tools for Visual Studio* and download **Build Tools for Visual Studio 2026**. Run it, tick **Desktop development with C++**, and click **Install**. Leave the ticked items on the right as they are.
2. **Git and xmake.** Open the Start menu, type `PowerShell`, open it, and paste these two lines (press Enter after each):
   ```
   winget install --id Git.Git -e --source winget
   winget install --id Xmake-io.Xmake -e
   ```
3. Sign out of Windows and back in, so the new tools are found.

**Building:**

1. Extract this project to a simple folder outside OneDrive, for example `C:\Mods\FastTravelTimeInfo`.
2. Double-click **`build.bat`**. If Windows asks whether to run it, choose **Run** / **More info → Run anyway**.
3. The first build downloads its libraries and compiles them, so it can take 10 to 30 minutes. Later builds take about a minute.
4. When it says **Done**, `FastTravelTimeInfo-mod.zip` is in the same folder. Install it as described under *Installing with Vortex*.

If it stops with an error, the window stays open. Copy the first lines that mention `error` and send them to whoever is helping you.

### Option B: build on GitHub

GitHub can do the same thing for free on its own Windows machines:

1. Sign in to <https://github.com> (a free account is enough).
2. Click **+** (top right) → **New repository**. Name it `FastTravelTimeInfo`, choose Public or Private, and click **Create repository**.
3. On the new repository's page, click **uploading an existing file**. Drag in **everything inside** this folder (including the `.github` folder) and click **Commit changes**.
4. Open the **Actions** tab. A run called **Build plugin** starts by itself and takes roughly 5 to 15 minutes. Wait for the green tick.
   - If the Actions tab shows nothing, the `.github` folder was probably skipped during upload. Click **Add file → Create new file**, type `.github/workflows/build.yml` as the name, paste in the contents of that file from this folder, and commit.
5. Click the finished run and download **FastTravelTimeInfo-mod** under *Artifacts*. That zip is the mod.

## Installing with Vortex

Drag `FastTravelTimeInfo-mod.zip` onto Vortex's **Mods** page, enable it and deploy. It places:

```
Data\SKSE\Plugins\FastTravelTimeInfo.dll
Data\SKSE\Plugins\FastTravelTimeInfo.ini   (the default settings)
```

On the first start, the plugin adds your own settings file, `Data\SKSE\Plugins\FastTravelTimeInfo_User.ini` (see *Settings*).

To uninstall, disable or remove it in Vortex. It does not touch save games. Your settings file stays behind; delete it if you don't plan to reinstall.

To update, install the new zip over the old version. Your settings are kept (see *Settings*).

## Settings

Options include 24-hour or 12-hour clock, whether to show the date, an optional straight-line distance line in metres or kilometres, the line spacing of the flyout, an optional translucent dark background behind it (with adjustable opacity and corner rounding), and the label text. There are two ways to change them:

- **Your settings file:** `Data\SKSE\Plugins\FastTravelTimeInfo_User.ini`, next to the defaults. Changes take effect the next time you start the game. If you used version 0.1.5 to 0.3.5, your file is still `Documents\My Games\Skyrim Special Edition\SKSE\FastTravelTimeInfo.ini` (on GOG, the folder is `Skyrim Special Edition GOG`) until you move it; see below.
- **In-game menu (optional):** if [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352) is installed, a **Fast Travel Time Info → Settings** page appears in its menu. Changes there apply straight away and are saved to your settings file automatically. The page also shows the calibration status, a live preview, a **Reset calibration** button, a **Reload INI** button (for edits made while the game is running) and, while your settings are still in Documents, a **Move settings to Data folder** button.

The plugin creates your settings file from the defaults the first time the game starts. **Updates never replace it**, because the mod's download never contains a file with that name. When a new version adds options, they are copied into your file with their default values and explanations; nothing you have set, changed or commented out is touched. The `FastTravelTimeInfo.ini` inside the mod only holds the defaults: once your own file exists, editing it has no effect.

**Settings in Documents from an earlier version.** Versions 0.1.5 to 0.3.5 kept the settings file in `Documents\My Games\Skyrim Special Edition\SKSE`. If you have one there, it stays in use after updating, so nothing changes until you decide. To move it next to the mod, where most mods keep their settings, either press **Move settings to Data folder** on the in-game settings page, or move the file to `Data\SKSE\Plugins` yourself and rename it `FastTravelTimeInfo_User.ini`. Once `FastTravelTimeInfo_User.ini` exists, the plugin uses it and ignores the Documents file. The calibration file and the log stay in Documents.

**Mod managers:** the plugin creates `FastTravelTimeInfo_User.ini` itself, so it is not part of the mod in your mod manager. Vortex leaves it in place through updates (and after uninstalling). In Mod Organizer 2 it appears in *Overwrite*, where you can leave it or turn it into a mod of its own.

SKSE Menu Framework is not required. Without it, the plugin works exactly the same and is configured through your settings file only.

When the menu saves, it changes only the values you changed. Comments and lines you have disabled with `;` are left as they are.

## If the lines do not appear

Check `Documents\My Games\Skyrim Special Edition\SKSE\FastTravelTimeInfo.log`:

- **"Hooked MapMenu::AdvanceMovie"** missing → SKSE or Address Library is not installed or is the wrong version.
- **"Map marker flyout not found"** → another mod has replaced the world map interface file (`Interface\map.swf`), and its flyout works differently.

## For developers

`build.bat` runs the equivalent of:

```
git clone --depth 1 --branch v15.0.1 --recurse-submodules --shallow-submodules https://github.com/alandtse/CommonLibSSE-NG.git lib/commonlibsse-ng
xmake config -m releasedbg -a x64 --yes
xmake build --yes FastTravelTimeInfo
powershell -ExecutionPolicy Bypass -File tools\package.ps1
```

## Credits

- [CommonLibSSE-NG](https://github.com/alandtse/CommonLibSSE-NG) (GPL-3.0-or-later with plugin exceptions)
- [spdlog](https://github.com/gabime/spdlog) (MIT), used through CommonLibSSE-NG for the log file
- [SKSE Menu Framework](https://github.com/QTR-Modding/SKSE-Menu-Framework-3) by Thiago099 / QTR-Modding: its API header is included in `extern/SKSEMenuFramework` (GPL-3.0) for the optional in-game menu
- The SkyUI team, whose reconstructed vanilla interface source documents how the world-map marker flyout works.

## Changelog

- **0.3.6**: Your settings file can live next to the mod: new installations keep it in `Data\SKSE\Plugins\FastTravelTimeInfo_User.ini`. A settings file in Documents from 0.1.5 to 0.3.5 stays in use after updating, until you move it with the new **Move settings to Data folder** button on the in-game settings page, or by hand. Updates still never replace your settings.
- **0.3.5**: Leaner: FTTI no longer measures the flyout's font, text sizes and text shadow, which only Fast Travel Arrival Planner's old SKSE Menu Framework panel used (the planner reads the flyout's look itself since its 0.2.0). The *Flyout text* and *Flyout structure* log lines are gone with it. The flyout's colours and the background settings are still passed to the planner. Nothing changes on screen.
- **0.3.4**: Tooltips on the settings page in SKSE Menu Framework wrap at half the page's width, so a long one never runs off the screen.
- **0.3.3**: Log only: once per session, the log describes how the map's flyout is built (*Flyout structure: ...*), to find where an interface mod draws its text shadow.
- **0.3.2**: For Fast Travel Arrival Planner: the flyout's text is measured only once it has finished growing into place (0.3.1 measured it at 20 % of its size), and by its line height, which is how the planner's panel sizes fonts. The text shadow is searched for in everything the flyout sits in; when it cannot be found, FTTI says it could not tell instead of reporting no shadow.
- **0.3.1**: For Fast Travel Arrival Planner: the flyout's text size on screen is now measured against the game's screen size (0.3.0 could come out far too small), the text shadow is also read from Scaleform's own text shadow, and FTTI says when it could not read a shadow at all. The *Flyout text* log line shows every step of the measurement.
- **0.3.0**: For Fast Travel Arrival Planner 0.0.10: FTTI also tells the planner the flyout's font (after the game's font configuration), its text sizes on screen and its text shadow, so the planner's panel can match any interface mod. The log records them (*Flyout text: ...*). Nothing changes on screen.
- **0.2.0**: For Fast Travel Arrival Planner 0.0.8: FTTI tells the planner the colours of the map's location flyout, read from your interface mod while the game runs, and its own background settings, so the planner's panel can match the flyout. The log records the colours (*Flyout colours: ...*). Nothing changes on screen.
- **0.1.9**: Estimates for trips into and out of Fort Dawnguard, out of the Forgotten Vale, and similar areas, measured between where both places sit on Skyrim's map, as the game does (tested within 2–6% of the game's time). They are marked approximate (~) and are not used for learning. Trips into the Vale still show no estimate, because the game passes no time there.
- **0.1.8**: Fix: Markarth showed no estimate since 0.1.6. It shares no land with the area around it, which 0.1.6 took to mean it had coordinates of its own, but it sits on Skyrim's map unshifted, so its coordinates are Skyrim's. Areas like it count as part of Skyrim again. The log now also gives positions for trips without an estimate.
- **0.1.7**: Log only, nothing changes on screen. For a trip into or out of another worldspace, the log now records how long the game took and how far apart the two positions are, plus each area's map placement. This shows whether such an area (for example Fort Dawnguard) could share Skyrim's coordinates after all. The repeated *No estimate for ...* lines are gone: one line per pair of areas is enough.
- **0.1.6**: Fix: trips into and out of the Forgotten Vale got an estimate (a wrong one) and could be used for learning. The Vale uses Skyrim's map, and 0.1.5 counted every area linked to Skyrim in this way as part of it. Now only areas built on Skyrim's own coordinates count as part of it (the walled cities); the Vale and similar areas count as separate. The log records each such decision once per session. Settings are kept as in 0.1.5.
- **0.1.5**: Your settings now live in their own file (`Documents\My Games\Skyrim Special Edition\SKSE\FastTravelTimeInfo.ini`), so updates no longer reset them; options added by future versions are merged in automatically. **Updating from 0.1.4 or earlier:** to keep settings you changed, copy your current `Data\SKSE\Plugins\FastTravelTimeInfo.ini` (in Vortex: right-click the mod → *Open in File Manager*) into that Documents folder *before* installing this version.
- **0.1.4**: No estimate (and no learning) for markers in another worldspace. Interface for the optional Fast Travel Arrival Planner add-on; without the add-on nothing changes.
- **0.1.3**: The flyout background now sits behind the text (it covered it before); less space above the location name; adjustable corner rounding (`iBackgroundCornerRadius`, also in the in-game menu).
- **0.1.2**: Optional translucent dark background behind the map flyout, with adjustable opacity (`bShowBackground`, `iBackgroundOpacity`, also in the in-game menu).
- **0.1.1**: Adjustable line spacing for the map flyout (`iLineSpacing`, also in the in-game menu).
- **0.1.0**: Optional in-game settings page for SKSE Menu Framework (live changes, saved to the INI), calibration status and reset, Reload INI. `bEnabled` now also works while the game is running.
- **0.0.1**: First release.
