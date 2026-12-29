# Rome Assistant

*by Myarta with Claude*

Shows where the Roman careers of a **Europa Barbarorum II** campaign stand, read straight from a **Medieval II: Total War** save (`.sav`): who is eligible for an office, who holds one, and when each term ends.

It never changes a save.

This repository holds releases only. The source code is not published.

![Rome Assistant in autumn 245 BC: three men eligible for office, two propraetors and two proconsuls, with their command stars and the provinces they govern](images/rome-assistant.png)

## Download

Get the latest zip from the [Releases page](../../releases/latest), unzip everything into one folder, and keep the files together.

## Requirements

- Windows 10 or 11, 64-bit.
- The free [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) from Microsoft. On that page, under ".NET Desktop Runtime 10", choose the Windows x64 installer.
- A Europa Barbarorum II save that has the Romani faction, in its mod's `saves` folder. Names, traits and offices are read from the mod's own data files.

## Using it

Start `RomeAssistant.exe`.

- **File > Load Save** (Ctrl+O) loads a save you pick, and remembers its folder.
- **Load Latest Save** (F5) loads the newest save in that folder. Starting the program does this too.

Until you have picked a save, the folder is `C:\M2EX\mods\EBII-rome\saves`.

## What it shows

- **Eligible for office**: every living Roman general or family member who is eligible for an office, and which one. Candidates for quaestor also carry their Roman Military Service level, 0 to III. The line below the list gives the autumn turn to have them in Rome by. In autumn, a shaded location means the man is not in Roma.
- **Praetors and propraetors**, and **Consuls and proconsuls**: longest in office first, with the years served, the winter the term ends and the turns left. Shaded rows leave office within a year.

Each man is listed with the name the game shows, the name to use in the console, his age and where he is. The **Command** column has his command stars on the campaign map, 0 to 10, and is blank for a man who is off the map. The **Notes** column names the province he governs, if any: `[Sicilia]`.

## Disclaimer

This is an unofficial fan tool. It is not affiliated with or endorsed by Creative Assembly, SEGA, the Europa Barbarorum team or the M2EX project.
