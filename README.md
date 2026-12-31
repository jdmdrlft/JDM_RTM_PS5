# JDM - RTM PS5

Desktop tool for the native PS5 edition of GTA V 1.73, for Windows and Mac.
Version 0.9.5 beta, made by **jdm_drlft**.

This is a separate program from JDM - RTM (PS4). It does not work with the PS4 edition or with any other game version.

## Requirements

- A jailbroken PS5 running kstuff. Built for firmware 14.42.
- ps5debug-NG v1.3.5 or later loaded on the console. It is not included.
- GTA V for PS5, version 01.011.001: PPSA01721 (Europe) or PPSA03420 (America).
- Windows 10 or 11 with .NET Framework 4.8, or macOS 12 or later (Apple Silicon or Intel).
- The computer and the console on the same network.

## Installation

Download the tool from the [Releases](../../releases) page. What changes in each version is in [CHANGELOG.md](CHANGELOG.md).

**Windows.** Extract the zip to a folder of your own and open `JDM - RTM PS5.exe`. Do not run it from inside the zip.

**Mac.**

1. Drag `JDM - RTM PS5` to Applications and open it.
2. The first time, macOS warns that it cannot verify the developer. Go to System Settings > Privacy & Security and
   click "Open Anyway". You only need to do this once.
3. Allow access to the local network. If you declined it: System Settings > Privacy & Security > Local Network.

## First use

1. Load kstuff and ps5debug-NG on the PS5.
2. Start GTA V and enter Online with your character.
3. Type the IP address of the PS5 and press `CONNECT PS5`, then `CONNECT GTAV`.
4. The first time, the tool reads 6 stats and shows them to you. Compare them with Pause > Stats and accept only if they
   match. Nothing is written until you do.
5. Choose Character 1 or 2, make your change and switch sessions to see it.

The `Loader` field (9021) is only used when ps5debug-NG is not loaded. In that case, put `ps5debug-NG.elf` in the data
folder and the tool sends it to the ELF loader.

## Features

| Tab | What it does |
| --- | --- |
| Main | The 20 outfits (name, components, import and export, show the ones the game hides), weapons and ammo, teleport, Fast run, Max stats, Max health, K/D, LS Car Meet, Arena War, CEO cash, Pegasus, Unlock all and properties |
| Names | Names of the organization, office, MC, clubhouse, yacht, nightclub, acid lab and pets, with a preview |
| Vehicle | Colours, parts, wheels, tire design, liveries with pictures, neons, plate and saving to the garage |
| Garage Editor | The same for saved cars, blank or custom plates on all of them at once (BLANK ALL, NAME PRESET), Save all cars, Restore cars, garage import and export, and modded interiors for the Terrorbyte, Avenger and MOC |
| Tattoo Editor | Every tattoo, named in the language of your computer and in English. Import and export of presets (.json) |
| Heist Editor | Cayo Perico, Diamond Casino, Doomsday, apartment heists, Kortz Center, other jobs, supplies and cooldowns |
| Stats Editor | Stats by group, 1536 packed stats and Career Progress |
| Money-Rank | Money, rank and RP |
| Debug | Checks and your own lists of stats |

## Files

On Windows they are kept in the folder of the program. On Mac, in `~/Library/Application Support/JDM-RTM-PS5`
(Finder > Go > Go to Folder).

- `rtm.log`: a record of everything the tool does. Look here first if something fails.
- `garage_backups`, `rank_backups` and the `*_backup_*.txt` files: copies of the previous values.
- `livery_images`: livery pictures, downloaded from the GTA wiki when you open each car. To use your own, put it in the
  folder of the car with the number of the livery: `livery_images/calico/3.png`.
- `packed_extra.txt`: create it to add your own packed stats, with lines such as `pbool 110 1 | Clothes | Name`.

## Status

This is a beta. On a real PS5 with firmware 14.42, the log confirms: connection, weapons, Unlock all, Pegasus,
properties, Fast run, K/D, teleport, importing vehicles and outfits, editing garages, reading tattoos, money and the Avenger
interior. Everything else has only been tested with a simulated PS5.

## Safety and risks

- The tool never reads or writes the code of the game, and it stops if the version is not 01.011.001.
- The game can crash. Make one change at a time.
- There is a risk of a ban in Online. Use an account you can afford to lose.
- Career Progress, also as part of Unlock all, raises earnings counters that other players can see.

## Credits and license

(c) 2026 jdm_drlft. [MIT License](LICENSE).

The tool builds on the work of other people. The base, the addresses, the data and the third-party images are listed in
[CREDITS.txt](CREDITS.txt), together with their license notices.

Grand Theft Auto, Rockstar Games and PlayStation are trademarks of their respective owners. This program is not
affiliated with them.
