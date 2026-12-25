# KH2FM PS2 to Steam save converter

Brings a Kingdom Hearts II Final Mix save from PCSX2 into a Load Game slot of the Steam version. Everything runs on your own PC. You need Python 3.9 or newer, the PS2 save, and one save made in the Steam game.

1. Download this repo (**Code → Download ZIP**) and unpack it. Close both games and let Steam Cloud finish syncing.
2. Find your PS2 card. PCSX2 shows the folder under **Settings → Memory Cards**, usually it is `Documents\PCSX2\memcards\Mcd001.ps2`. For a folder card, use the folder that holds the single saves.
3. Find your Steam save, `KHIIFM_WW.png`, in `Documents\My Games\KINGDOM HEARTS HD 1.5+2.5 ReMIX\Steam\<your Steam ID>\`.
4. Open a terminal in the unpacked folder. The first command lists the saves on the card, the second copies PS2 slot 1 into Steam slot 2. Put in your own paths and numbers.

   ```bat
   py -3 kh2save.py list "C:\cards\Mcd001.ps2"
   py -3 kh2save.py convert "C:\cards\Mcd001.ps2" --source 1 --into "C:\saves\KHIIFM_WW.png" --slot 2
   ```

Then open **Load Game** and choose slot 2. On Linux or macOS use `python3` in place of `py -3`. On Windows you can also drag the card onto `list-saves.bat` to see the list.

- **Slots.** Steam slots go from 1 to 99. An occupied slot is only replaced with `--replace`. The system file stays as it is. `--out imported.png` writes a separate file instead.
- **Undo.** Close the game and copy the timestamped `.bak` beside your Steam save back over `KHIIFM_WW.png`.
- **Cards.** 8, 16, 32 or 64 MiB PCSX2 images and folder cards, from the Japanese or the US edition of Final Mix. If both have the same slot number, give `--source` the full folder name from `list`. The original US/EU KH2 and emulator save states do not work.
- **Mods.** A modded save needs the matching mod on PC. The list shows the vanilla difficulty names. `--nmc-rmc` only works for one save, the level 25 Underworld Entrance checkpoint of the original mod's V0.20 release: it moves room flags and Drive Form rewards over for [Roxas May Cry](https://github.com/dexedrne/roxas-may-cry).
- **Tests.** `python3 -m unittest -v`. They use generated memory cards and check that nothing outside the chosen slot changes.

More Kingdom Hearts mods and tools: [vyvanse.beer/kh-mods](https://vyvanse.beer/kh-mods/). The converter is [MIT](LICENSE) licensed.
