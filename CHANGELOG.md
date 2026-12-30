# JDM - RTM PS5 changelog

Every version is a beta. The most recent one comes first.

## 0.8.2 - December 30, 2026

### Changed
- README, changelog, build notes and tests are now in English.

## 0.8.1 - December 30, 2026

### Changed
- Third-party license notices moved to `CREDITS.txt` instead of separate files.

## 0.8.0 - December 30, 2026

### Added
- README and this changelog, replacing the old text file.
- Visual Studio solution in the source code.

### Changed
- New client of its own to talk to ps5debug-NG. It replaces the external library used before.
- Code reorganized into `JDM.RTM`, `JDM.RTM.Names` and `JDM.RTM.Network`.
- Extended credits.
- Clearer descriptions of the options.

### Fixed
- If the console closed the connection in the middle of a read, the tool could wait forever. It now shows the error.

### Removed
- Code from the PS4 version that was not used here.

## 0.7.0 - December 30, 2026

### Added
- Main > Max stats: stamina, strength, lung capacity, driving, flying, shooting and stealth at 100.

### Fixed
- Unlock all could go one value at a time without saying so when the game handed out memory it could not use. It now asks
  for another block and, if it still has to go slowly, the log says how much is left.

## 0.6.0 - December 30, 2026

### Added
- Picture and name of every livery in Vehicle and Garage Editor.

### Fixed
- Garage Editor skipped the window tint of some vehicles, such as the Avenger.
- The message about the script thread now explains that the game is loading or changing session.

## 0.5.0 - December 30, 2026

### Added
- Tire design in Vehicle and Garage Editor, depending on the type of wheel.
- Terrorbyte: colour and wall design chosen separately, with 25 modded interiors.
- Stats Editor > Career progress, with 35 sections.
- Packed stats: mansion decoration, Gun Van location, cutscenes and more weapons.
- Heist Editor > Other jobs: Cluckin' Bell equipment and Oscar Guzman extras.

### Changed
- Tattoo Editor: first column in the language of the computer, second column in English.
- Unlock all includes the packed stats lists and Career Progress.

## 0.4.0 - December 29, 2026

### Added
- 215 more packed stats: 2026 and Kortz Center clothing, Ghosts Exposed and Skeleton Bodysuit.
- Face paint page, with 124 paints, makeup styles and blushers.
- Kortz Center: paintings for the mansion, Career Progress, awards and the Raiju livery.

## 0.3.0 - December 29, 2026

### Added
- Stats Editor > Packed stats, with 1278 values, a copy before writing and Undo last write.
- Premade garages ready to import.

## 0.2.0 - December 29, 2026

### Added
- Garage Editor and Save to garage.
- Business, Inventory and Heists pages in Stats Editor.
- Other jobs and Supplies in Heist Editor.
- Export all outfits.
- Real firmware of the console shown in the window.

### Changed
- Import multiple accepts several files, or one file with several outfits, and saves a copy first.
- Reading the car is much faster.
- The tool warns you and does nothing when the game is not in Online.

### Fixed
- The 20 outfits did not show up.
- The tattoo list did not load.

### Removed
- Test notification, CEO name privileges, Watch CEO name, Test frame hook and the code dump. Several of them need to read
  or change the code of the game, which is blocked on 14.42.

## 0.1.0 - December 29, 2026

- First version for PS5, separate from JDM - RTM (PS4), for Windows and Mac.
