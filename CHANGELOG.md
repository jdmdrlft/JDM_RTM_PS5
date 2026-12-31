# JDM - RTM PS5 changelog

Every version is a beta. The most recent one comes first.

## 0.9.5 - December 31, 2026

### Fixed
- Fixed a problem with money.

## 0.9.4 - December 31, 2026

### Fixed
- **Imported outfits were in the tool but not in the game.** Each time you change clothes, and when it starts, the game hides
  the outfits that wear something your character does not own, so often only one was left. Now importing an outfit, or saving
  its components, also makes those clothes yours. Clothes that Rockstar keeps locked (events, or never released) cannot be
  kept that way: the log says which ones, and they stay until you close the game. Still to be confirmed on a real console.
- **Editing a car took 13 seconds instead of 4 after restarting the game.** On that session the console refused every block
  of memory for the fast mode, and the tool tried again with each change. The fast mode now goes next to the hook that the
  game is already running, so it does not depend on that. Still to be confirmed on a real console.
- New cars do not use the save slot 0 while there is another one free: it is the only one that the game places again when it starts.

### Added
- Main > **SHOW ALL IN GAME** (over the list of outfits): shows again the outfits that the game hid. They have the mark
  `hidden in game` in the list.
- Refresh garages says when a car is in another garage or space than the last time (`MOVED`).

## 0.9.3 - December 31, 2026

### Fixed
- **What was written in the garage went back to how it was after closing the game.** The tool asked the game to save in a
  different way from the game itself. Now it asks exactly like the game does. This affects everything saved in the character
  (cars, plates, colours, unlocks and stats), not only the cars. Still to be confirmed on a real console.
- If the console says that it could not save, the log says so instead of "accepted".
- The mark that builds a car again in the garage is no longer saved with the car.

### Added
- Garage Editor > **RESTORE CARS**: the tool keeps a copy of your cars on the PC (`garage_backups/cars_MP0.txt`). If any of them
  comes back without its paint or parts, or as it was before your changes, Refresh garages says which one and what changed,
  and this button puts it back.
- Refresh garages says if every car is saved with its paint and parts, or which ones are not.
- BLANK ALL and NAME ALL also save whole the cars that an older version left half saved.

## 0.9.2 - December 31, 2026

### Added
- Garage Editor > **BLANK ALL**: an empty (ghost) plate on every vehicle you have saved, in all your garages.
- Garage Editor > **NAME PRESET**: type up to 8 letters, numbers or spaces (for example JDM) and press **NAME ALL** to put
  that plate on every vehicle. **Undo plates** puts back the ones you had.
- Garage Editor > **Save all cars**: saves every vehicle again with its parts. Use it once for cars added with an older version.
- **Max health** (under Max stats): the five health upgrades of ranks 20 to 100.
- Give all weapons: 14 more weapons of 1.73, such as the Stun Rod, the Battle Rifle or the Tactical SMG, and the parachute.

### Changed
- Max health, Unlock all and Give all weapons are highlighted.
- Give all weapons also saves the weapons as yours, so the game gives them back in the next session. It now says how many
  your character really has.
- Export all leaves out the empty outfit slots.

### Fixed
- **Cars lost after closing the game.** The game builds the garage again from the stats every time it starts, and the tool
  only left the model there. Now it writes the whole car (parts, paint, plate, insurance), as the game does, after adding,
  replacing, editing or undoing. Each new car also goes to the slot of its own space.
- Cars could go to the three bicycle spaces of a garage, where the game saves no parts and no plate. Now only bicycles go there.
- **Outfits imported into empty slots did not show up in the game.** The slot was not marked as saved. It also asks the game
  to save after importing.
- Empty outfit slots can be selected, so you can import without replacing the outfits you have. An outfit without a name gets one.
- Import multiple: a file with several outfits without names was read as only one. Names at the end of each outfit and titles
  on their own line work too.
- Set rank and the garage options say which character you have to choose when the wrong one is selected.
- "Vehicle change incomplete" came up only because the car was not your personal vehicle.
- Read tattoos tries again by itself when the game is still busy after changing session.
- Long lists were slow because the PS5 often refused the memory for them. The tool now asks for it in another way.

## 0.9.1 - December 31, 2026

### Added
- Tattoo Editor: Import and Export of presets in JSON files. Tattoos are found by part of the body and name, so presets of
  other tools with names work too. Import only ticks them: press Save to character to write them.

### Fixed
- When the PS5 stopped answering, the tool kept using the broken connection and everything after it could fail. Now it
  disconnects and tells you to connect again.
- Tattoo Editor: the column of names was repeated when the computer is in English.

## 0.9.0 - December 31, 2026

### Added
- **Unlock all**: 197 more stats. Holiday liveries, chameleon wheel paints and plates, login shirts, hipster shirts, rank
  clothes, weapon kits and parts, car parts and clothes given by Rockstar.
- **Heist Editor > Supplies > Reset cooldowns**: puts to 0 the waiting times of heists, businesses, missions, robberies and
  peyotes that are running. The old values are saved first in a `cooldown_backup` file.

### Changed
- The window can be resized for real. The lists, the garages, the vehicle options, the tattoos and the log use the extra
  room when it grows.

### Fixed
- When the window was made small, its content could jump to one side or disappear.
- Tire design said nothing when the car had stock wheels. It now explains that you have to choose a wheel first.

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
