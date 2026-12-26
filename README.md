<p align="center">
  <a href="https://ko-fi.com/N4N32AC2LY"><img src="docs/images/buy-me-coffee.svg" alt="Buy me Coffee" width="220" height="42"></a>
</p>

<p align="center">
  <img src="docs/images/gtee-clubhouse-logo.png" alt="GTee Clubhouse" width="600">
</p>

<h1 align="center">GTee Clubhouse</h1>

<p align="center"><strong>Your GT collection starting in 1989</strong></p>

<p align="center">
  <a href="#download">Download</a> &nbsp; | &nbsp;
  <a href="#release-history">Release history</a> &nbsp; | &nbsp;
  <a href="#getting-started">Setup guide</a> &nbsp; | &nbsp;
  <a href="SUPPORT.md">Support</a> &nbsp; | &nbsp;
  <a href="https://github.com/GTeeClubhouse/gtee-clubhouse-releases/issues">Report an issue</a>
</p>

GTee Clubhouse brings decades of arcade golf, and more, into one visual library. Browse your games, add supported originals, set up your controls once, and launch from a desktop or a cabinet. From the original GT Golf through GT Fore!, GT LIVE Nighthawk and GT LIVE Titan, plus Power Putt, Silver Strike bowling, Target Toss Pro and the bowling Classics, Clubhouse brings game setup and everyday management into the same interface, on NVIDIA and AMD Radeon graphics.

![GTee Clubhouse logo, main menu, and feature highlights over a tropical golf course](docs/images/github-social-preview-v3.jpg)

## Disclaimer

GTee Clubhouse is a launcher for legally owned backup copies of your own software and games. No Incredible Technologies (IT) game software, game source code, or game data is distributed with this launcher, and no GT game source code is used to build it. We do not provide any games or game data. All backups are supplied by the user and must correspond to software and games they legally own; users are responsible for ensuring they have the right to use their backups.

## ⛳ We’re going ONLINE with GTee Clubhouse!

**0.5.0 Beta brings GTeeNET to FOUR GT GAMES.**

Two editions support full online rounds. The other two support player check-in while full online rounds are in development.

[Register with Temporal Teeoff and link your account](#set-up-gteenet), then look for the **GTeeNET** badge in your Library.


## Download

[**Download GTee Clubhouse for Windows**](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/latest) · [All releases and release notes](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases)

Choose the **Setup.exe** asset on the release page. Check the version shown there for availability. GTeeNET requires **0.5.0 Beta** or later.

Use Windows 10 or 11 x64 with an NVIDIA or AMD Radeon GPU. To update, close Clubhouse and your games and run Setup in the same installation folder. Your settings and saved databases stay in place.

## Set up GTeeNET

Register the **cabinet** once on the Windows PC where you play. Your cabinet identity file identifies that PC. Sign in to your **Temporal Teeoff account** with a separate cardless ID and PIN.

### Register your PC and get its cabinet file

1. Open **Profile** on the PC you want to register. Choose **Register with Temporal Teeoff ↗**. Clubhouse opens [Temporal Teeoff](https://temporalteeoff.com/) with this PC’s GTee ID. If the ID is missing, check **Settings** and reopen registration from **Profile**.
2. Follow the browser prompts to create your Temporal Teeoff account or use your existing account and finish registering this Windows cabinet. The registration link expires after five minutes. If it expires, reopen it from **Profile**.
3. Download the cabinet identity file (**.cid**) for this PC. Keep it private. In Clubhouse, open **Profile → Cabinet connection → Add CID file…** and select the downloaded file.
4. Check for **CID ACCEPTED** and confirm **Network** is set to **GTeeNET**. The green message confirms that Clubhouse accepted the file. You’ll check the connection when you sign in to a game.

### Sign in to play

1. To link your account, open **Profile → Temporal Teeoff account**, enter your **Cardless player ID** and four-digit **PIN**, then choose **Link Temporal Teeoff account**. For automatic entry, check **Auto-Login (in-game)** before linking.
2. Launch a game with the **GTeeNET** badge. Choose **Enter Cardless ID** in the game, even with Auto-Login enabled. Enter your ID and PIN if prompted.

Use **Temporal Teeoff Locker ↗**, **Temporal Teeoff Records ↗**, or **Temporal Teeoff Contests ↗** on Profile to open the website. Browser sign-in uses your cardless ID and PIN. **Unlink account** removes the link from Clubhouse.

On your first GTeeNET launch, Clubhouse backs up your existing save in `User\Database Backups` before linking the game.

## Release history

Every release installs over the earlier ones and keeps your games, settings and saved databases. Full notes, checksums and source archives are on the [releases page](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases).

### 0.5.2 Beta (hotfix for 0.5.1)

- **Game removal.** Games & Databases now recognizes files created when you link a game to GTeeNET. Removing a game deletes its local Clubhouse saves. Export a backup first if you want to keep them.
- **Controller focus.** Games linked to GTeeNET now use the same startup focus controls as other games, including when you play offline. This addresses a problem that could require a mouse click before controller buttons worked.

### [0.5.1 Beta](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/tag/v0.5.1-beta)

- Fixed an internal server issue affecting online play.
- **Shot Shaper** moved from Fly-By to **Help**. Hold Help for one second to toggle the chart for the current game. Set the default in **Global Game Settings**.
- Fixed Shot Shaper appearing during online player stats and disappearing after the first hole in GT LIVE 2026.
- Fixed the delay before **Play** returned after leaving Arcade Collection. Clubhouse also remembers your selected editions.

### 0.5.0 Beta

- [Play online with GTeeNET](#set-up-gteenet). Register your cabinet with **Temporal Teeoff**, then use cardless sign-in or automatic login in the game.
- **Silver Strike League Night** joins Games & Databases. Select the folder containing `LeagueNight-Landscape.exe` and `cabinet-controls.json`. Clubhouse uses your Input Setup bindings and launches Landscape. Run Portrait separately.
- **Library preferences** now remember Installed, sort direction and Modern/Classic/All when you reopen Clubhouse.
- **Runtime Engine 1.3** improves trackball handling, including rapid input from the Tankstick.
- **Delay of Game** turns off automatically during supported sessions. Clubhouse restores the operator setting on exit.
- **Game Settings** adds Difficulty for supported games and separate switches for Raw Talk and Poker. Input Setup adds a Test key for Classics.
- **Database setup** gives slower drives more time. If a first import was interrupted, select **Needs setup → Retry database setup** when offered. Clubhouse checks whether it can safely move the unfinished copy aside before trying again.
- **Profile** controls stay editable during unrelated runtime checks. Clubhouse also handles closed sessions more reliably when you start a game.

### 0.4.3 Beta (December 2026): Windows Security fix

- Windows Security no longer removes a Clubhouse file (Trojan:Linux/Multiverze!rfn warning). Power Putt LIVE 2012 and 2013, Arcade Collection and Add Games work again.

[0.4.3 release notes](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/tag/v0.4.3-beta)

### 0.4.2 Beta (November 2026): Raw Talk and Poker modes

- **Raw Talk/Poker Enabled** in Global Game Settings, on by default: Raw Talk and the Poker and Vegas modes in Power Putt, Silver Strike, Target Toss Pro and Arcade Collection. Clubhouse sets them before every launch.
- The four Global Game Settings checkboxes share one row. Unlock all clothing and Unlock all equipment are on for new installations.

[0.4.2 release notes](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/tag/v0.4.2-beta)

### 0.4.1 Beta (November 2026): fixes for the new games

- Silver Strike Bowling (2004) no longer uses more and more memory until it closes.
- Golden Tee LIVE 2007 no longer minimises itself on the first button press.
- Golden Tee LIVE 2019 and newer, and TITAN, start with any game setting switched off.
- Games that asked for money on their first start on a new database now begin in Free Play.
- Buttons assigned to mouse buttons work in the Clubhouse menus.
- Add games says which of your other games has a missing file.

[0.4.1 release notes](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/tag/v0.4.1-beta)

### 0.4 Beta (November 2026): fifteen more games and a cabinet front end

- **Nine more arcade games:** Power Putt LIVE 2012 and 2013, five Silver Strike bowling games, and Target Toss Pro Bags and Lawn Darts & Bags. No money needed by default; Graphics Quality and AMD Radeon support as in the golf games.
- **Six more Classics:** Capcom Bowling, Strata Bowling, three World Class Bowling games and Shuffleshot, with bezels and artwork.
- **The Library is a front end:** pick a game and it plays. Two looks: **GTee Classic** (a poster wheel) and **GTee Modern** (a grid).
- **Input Setup:** assign each control once, for Clubhouse and the games. Trackball browsing and an on-screen button guide; GTee Classic also works with a mouse or trackpad alone.
- **Shot Shaper** — In 0.5.1 Beta and later, hold **Help** for one second while aiming to toggle the swing chart. In 0.5.0 Beta, hold **Fly-By**.
- **Profile initials** in Power Putt, Silver Strike and Target Toss Pro Bags; **Alt Club Change Left and Right** in every golf edition and the new games.
- **Borderless window mode** for capture programs.
- **Faster and lighter:** games start sooner with a shorter black screen, and Clubhouse uses far less processor while it waits.
- **GTeeID:** an anonymous ID for your PC in bug reports.
- Fixes include the AMD white golfer in LIVE 2025, Play locking after about 256 sessions, the hole overview in LIVE 2015 and 2016, and LIVE 2013, 2016 and 2018 refusing to start again.

[0.4 release notes](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/tag/v0.4.0-beta)

### 0.3 Beta (November 2026): every Golden Tee game on AMD Radeon graphics

- **For the first time, every Golden Tee game runs on AMD Radeon graphics**, from the Classics through GT LIVE Nighthawk and GT LIVE Titan, with the same speed-ups as on NVIDIA and no changes to your game files.
- **Reset stuck session** in Session & diagnostics unlocks Play without reinstalling.
- Games start on Windows set to a language other than English; with Custom resolution off, games use your display's resolution.
- Laptops with two graphics adapters run games on the high-performance one.
- Setup can update, repair or uninstall most locked installations; **Back up all databases** covers every database.

[0.3 release notes](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/tag/v0.3.0-beta)

### 0.2.2 Beta (November 2026): 3D grass is back

- 3D grass in the rough restored in LIVE 2025 Nighthawk and LIVE TITAN 2023-2024, 2025 and 2026.

[0.2.2 release notes](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/tag/v0.2.2-beta)

### 0.2.1 Beta (November 2026): less stutter

- **Less stutter in LIVE Nighthawk and Titan games:** Clubhouse does much less work on the one CPU core these games depend on. On a Core i7-6700K, LIVE 2026 Titan went from about 16 to about 25 frames per second at the first tee.
- Fixed "Database setup failed" when adding a game, Play returning to the menu on some PCs, and Clubhouse staying locked after a slow game exit (**Clear stuck session**).

[0.2.1 release notes](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/tag/v0.2.1-beta)

### 0.2 Beta (November 2026): better support reports

- Support reports include the games' own logs, graphics and driver details, and clearer setup errors; a reminder after each game asks you to send your log.
- Custom resolutions larger than the display are fitted to it; old session files are cleaned up automatically.
- Clearer messages for incomplete game folders and mismatched Classic ROMs.

[0.2 release notes](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/tag/v0.2.0-beta)

### 0.1 Beta (November 2026): the first release

- One visual library for Classic and Modern GT games, with a welcome screen and guided tour.
- Modern game setup with automatic database preparation; integrated MAME for the Classics.
- Keyboard, controller, mouse and trackball controls; fullscreen and second-screen marquee.
- LaunchBox and Big Box export, database backup and restore, repair and uninstall.

[0.1 release notes](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/releases/tag/v0.1.0-beta)

## Hardware requirements

- **Windows 10/11 x64.**
- **An NVIDIA GPU or an AMD Radeon GPU. Intel graphics are not supported.**
- At least 8 GB free for Clubhouse, plus space for your games, Play Cache, databases and backups. Setup also needs temporary space on the Windows drive.

## Main features

| Feature | What you can do |
| --- | --- |
| A front end for your cabinet | Pick a game and it plays. Choose **GTee Classic**, a wheel of posters over each game's artwork, or **GTee Modern**, a grid of games. |
| Welcome and guided tour | Start with the guided tour, or use the welcome screen's **Add Games** and **Theme** rows. Reopen the tour from General app settings. |
| NVIDIA and AMD Radeon | Every Golden Tee game and the arcade games run on NVIDIA or AMD Radeon graphics, with no changes to your game files. |
| Zero manual database setup | Clubhouse prepares supported Modern games and creates their private databases during game setup. No separate database-server installation or manual SQL configuration is needed. |
| Add multiple games | Select complete game folders individually, select several at once, or scan a parent folder for supported editions. |
| Classic games built in | Use the integrated MAME setup for the Classic library, with content checks, bezels, CRT effects, and other picture presets. Supply your own matching ROMs and CHDs. |
| Input Setup | Assign each control once for Clubhouse and the games: keyboard, Xbox/XInput, DirectInput, mouse or USB trackball. Browse the Library with a trackball, with an on-screen button guide. |
| Swing chart | In 0.5.1 Beta and later, **Global Game Settings → Shot Shaper** sets the default for every launch. Hold **Help** for one second to toggle it for the current game. Tap **Help** for help. In 0.5.0 Beta, hold **Fly-By** to toggle the chart. Adjust its position, size and image in Display settings. |
| Home Edition and game modes | Play without money by default, unlock clothing and equipment, and turn on Raw Talk and the Poker modes from Global Game Settings. |
| Global and per-game settings | Set shared defaults, then override supported options for individual editions. |
| Graphics quality controls | Choose Very Low through Very High presets and supported Advanced adjustments for eligible Modern editions. |
| Display modes | Fullscreen, Windowed or Borderless (for capture programs), customizable artwork and accent colors, and an optional marquee on a second display. |
| Auto-export to LaunchBox | Export all or installed games with metadata, artwork and ready-to-use headless launch commands, for LaunchBox and Big Box. |
| Backup and recovery | Back up and restore Modern databases individually or in batches, with recovery checks built into the workflow. |
| Built-in diagnostics | Review setup readiness, reset a stuck session, and send a support report from the app, identified by your anonymous GTeeID. |

## Able to play your full Library

Clubhouse brings the full span of GT history into one place. Its catalog covers these families:

| Family | Games |
| --- | --- |
| Early Classics | The original GT Golf and the early Golden Tee games, through the integrated MAME runtime |
| Fore! | The Golden Tee Fore! editions |
| GT LIVE Nighthawk | Golden Tee LIVE on Nighthawk hardware |
| GT LIVE Titan | Golden Tee LIVE on Titan hardware |
| Arcade games | Power Putt LIVE 2012 and 2013, Silver Strike bowling, Silver Strike League Night, Target Toss Pro, Arcade Collection |
| Bowling Classics | Capcom Bowling, Strata Bowling, World Class Bowling and Shuffleshot |
| Additional games | Further supported editions |

Exact game versions matter. A catalog entry does not mean every revision or hardware configuration is qualified; check the applicable release notes for edition-specific requirements and known issues.

## Database setup and recovery

To recover the save you had before linking a game, open **Games & Databases → Actions → Database → Restore offline DB**. Clubhouse removes the link on this PC and keeps a separate copy of your linked save.

Adding a supported Modern game handles the routine preparation for you. Clubhouse checks the selected original files, prepares its Play Cache, and imports the required original database backup into a private database when one is missing.

You do not need to install PostgreSQL separately, create database users, configure a system service, or run SQL commands. The required database runtime is managed by Clubhouse, with separate state for each edition.

**Zero manual setup does not mean the games run without databases.** Provide the complete supported original game folder, including its required backup and supporting files. A lone `game.bin` is not enough. Clubhouse keeps its managed runtime state separate from the original game content.

<details>
<summary>View the Games &amp; Databases interface</summary>

![Games and Databases settings showing Add games, readiness columns, and database backup and restore actions](docs/images/clubhouse-games-and-databases.png)

*Earlier development interface shown for orientation.*

</details>

## Getting started

### 1. Install Clubhouse

Run the [Windows installer](#download). For a fresh installation, choose an empty, writable folder. To update an earlier Beta, close Clubhouse and all games and choose the same installation folder.

Allow at least 8 GB free for installation, plus room for game files, Play Cache, databases and backups. Setup also uses temporary space on the Windows drive. On exFAT, setup warns that temporary private sessions use Local AppData on the Windows drive; settings and saved databases remain in the chosen installation folder.

Open **GTee Clubhouse.exe** after setup. Fresh installations start fullscreen in the GTee Classic look and show the welcome screen: choose **Guided Tour**, or use its **Add Games** and **Theme** rows. The runtime is bundled; no separate .NET or PostgreSQL installation is required.

You only need the Setup.exe file to install Clubhouse. The installer is not Windows Authenticode-signed and may show an unknown-publisher prompt; **SHA256SUMS.txt** on the release page lets you verify the download.

### 2. Add Modern games

1. Open **Settings > Games & Databases**.
2. Select **Add games** and choose your complete supported original game folder. Use Ctrl/Shift to select multiple folders, or scan their parent folder.
3. For Silver Strike League Night, choose the Windows game folder in **Games & Databases**. Play Cache and both database columns show `n/a`. For other Modern games, let Clubhouse finish content verification, Play Cache preparation, and database setup. The first setup can take time, depending on the game and drive.
4. Review the reported status. Resolve missing or incompatible files before continuing. If a file is missing but present in one of your other games, the message says where to find it.
5. Return to **Library** and pick the game to play.

### 3. Add Classic games

Use your legally owned backups from the **MAME 0.289 ROM set**, with the matching CHDs where required. Clubhouse bundles MAME 0.289; ROM sets from other versions may not match its content checks. Keep ROM ZIPs zipped and retain the required parent/BIOS files.

1. Open **Settings > MAME / Classics** and choose your existing ROM collection using the ROMs folder field, or use the default directory shown there.
2. Follow the default ROM folder's **ADD TO ROMS FOLDER.txt** instructions. Keep required ROM ZIPs and CHDs in their expected named game folders.
3. Keep ROM ZIPs zipped, and include any required parent ROM or BIOS files.
4. Select **Refresh** and check the ROM/CHD status. A green **Not required** entry is normal when that component is unnecessary.
5. Select the game in **Library** and play.

The Classic runtime and its routine configuration are integrated into Clubhouse; you do not need to set up a separate MAME frontend.

### 4. Set your controls and display

Use **Input Setup** to assign each control once: the same buttons work in Clubhouse and in the games. Start plays, Option goes back, Left and Right switch pages, and Exit leaves. Choose your trackball device or the appropriate mouse input mode, then adjust sensitivity to suit your setup.

Use **Global Game Settings** for display and game defaults, including Fullscreen, Windowed or Borderless mode, Unlock all clothing, Unlock all equipment, Disable Home Edition and Raw Talk/Poker Enabled. Use **Per-game settings** for supported edition-specific overrides. Classic picture filters, bezels, sensitivity, and volume are available under **MAME / Classics**. Switch between GTee Classic and GTee Modern in **General app**.

### 5. Connect your cabinet frontend

Clubhouse can run on its own or launch games through its headless entry point. Use **Headless launching** to obtain the command for your chosen game and saved settings.

**Auto-export games to LaunchBox with artwork and metadata.** Close LaunchBox and Big Box, choose your LaunchBox folder in Clubhouse, and select **Export** for all games or installed games. Clubhouse automatically creates the game entries, supplies their metadata and headless launch commands, copies available artwork assets, and adds the games to the Arcade platform and GT playlist.

Artwork includes clear logos, fanart backgrounds, marquees, posters, and available front-box and 3D-box images. The export handles the entries and assets together, so you can launch through LaunchBox or Big Box using your saved Clubhouse settings without building each entry by hand.

Review the overwrite/skip choice when matching entries already exist. Enable the optional second-screen marquee in the app's general settings if your cabinet has a marquee display.

## Backups and updates

To update, close Clubhouse and your games, then run the newest installer and choose the same installation folder. Your games, settings and saved databases are kept.

If Clubhouse needs repair, close it and your games, then run the installer again and select the same installation folder.

Uninstall through **Windows Settings > Apps > Installed apps**. Choose whether to keep your settings and databases or delete Clubhouse data and recovery backups. Original game folders outside the installation are preserved.

**Back up all databases** saves every Modern game database; **Restore Databases** lets you review matching backups before restoring them. Keep a separate copy of important backups.

Do not use **Remove game** as an update or repair shortcut: it can remove Clubhouse-owned progress, internal backups, and cache. Use the release's documented update or recovery process instead.

## Troubleshooting and support

- **Windows Security reports Trojan:Linux/Multiverze!rfn:** this is a false positive on 0.4, 0.4.1 and 0.4.2. Update to 0.4.3 or later using the [Windows installer](#download).
- **A Modern game will not add:** Confirm that the full original folder matches a supported version and includes the required database backup and supporting content.
- **A Classic game is unavailable:** Check its ROM, parent/BIOS, and CHD requirements in **MAME / Classics**, then select **Refresh**.
- **Play is blocked by a previous session:** Open **Session & diagnostics** and use **Clear stuck session**. If Play stays locked, use **Reset stuck session**; your games, settings and saved progress are kept.
- **Controls or graphics need adjustment:** Start with the documented defaults, check your assignments in **Input Setup** and any per-game overrides, and include your edition and settings when reporting a problem.
- **You need help:** Read [SUPPORT.md](SUPPORT.md), check [existing issues](https://github.com/GTeeClubhouse/gtee-clubhouse-releases/issues), and include your Clubhouse version, Windows version, game edition, and steps to reproduce the problem.

Support reports can be prepared and sent from the app's **Send support** page. They include graphics renderer and driver information, system and display details, clear setup failures, the games' own logs from recent sessions, and your anonymous GTeeID. Successful uploads show a confirmation; a selectable local ZIP path is available for manual sharing if upload fails. After each game, Clubhouse reminds you to send your log; please send one after every session, good or bad. Keep private databases, game files, account information and raw support archives out of public issues.

## Credits

Shot Shaper art for the swing chart: **Cor094**. Thank you!

## Buy me Coffee

[Buy me Coffee](https://ko-fi.com/N4N32AC2LY)

This repository contains public release documentation and support information. Game content, ROMs, CHDs, original databases, saved progress, and personal configuration are supplied separately and are not distributed here. Third-party notices and required corresponding source accompany the applicable release; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
