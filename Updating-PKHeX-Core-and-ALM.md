**Please note that updating the DLLs will put you on an UNSTABLE BUILD which can break the bot. Do not do this unless you understand what you are doing. Help is not provided for this use case; do not do this unless you can troubleshoot everything yourself.**

Note that you do not always need to update both at the same time, and they can be incompatible with each other. Again, this is why we encourage you only to do this if you know what you are doing.

If you are trying to make a new Pokémon legal, you likely can get away with only updating `PKHeX.Core.dll.` If you are trying to fix an error in generation, you may need `PKHeX.Core.AutoMod.dll`.

### Updating PKHeX.Core only
1. Download the latest compiled ManuBot.NET release from http://nightly.link/Manu098vm/ManuBot.NET/workflows/main/main/SysBot.Pokemon.WinForms.zip and extract the program to any folder (do not use cloud folders)
2. Download the latest PKHeX Development Build from https://projectpokemon.org/home/files/file/2445-pkhex-development-build/ and extract the PKHeX.Core.dll file in the ManuBot.NET folder created previously.
3. If, after updating, running ManuBot.NET gives you errors, or you receive errors when running bots, you will need to rebuild ManuBot.NET. Refer to the [Building the .sln](https://github.com/Manu098vm/ManuBot.NET/wiki/Building-the-.sln) page for how to get started.

### Updating PKHeX-Plugins and PKHeX.Core  
1. Follow the instructions for building [Bleeding Edge PKHeX-Plugins](https://github.com/santacrab2/PKHeX-Plugins?tab=readme-ov-file#building). This should also have you update PKHeX and the NuGet folder.
1. ManuBot.NET uses santacrab2's fork of [PKHeX-Plugins](https://github.com/santacrab2/PKHeX-Plugins), `cherrytree` branch.
1. To update PKHeX.Core, place the `PKHeX.Core.dll` you built into `SysBot.Pokemon\deps` folder in the ManuBot.NET repo.
   - If `PKHeX.Drawing.PokeSprite.dll` and `PKHeX.Drawing.dll` have been updated since last stable, you may need to add these to `SysBot.Pokemon.WinForms\deps`.
1. To update Auto-Legality Mod, place the `PKHeX.Core.AutoMod.dll` you built into `SysBot.Pokemon\deps` folder in the ManuBot.NET repo.
1. Build the solution for ManuBot.NET.