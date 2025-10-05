## Link Trade Bot
- The bot will trade from your first box & first slot. Be sure that is the box that opens when you view your box data.
- New Pokémon will be injected to this slot, so be sure you aren't storing anything here you don't mind losing.
	- By default, LGPE stores the Partner Pokémon in this slot. Be sure to move it to another slot before starting the bot.

## Operation through Discord/Twitch
- If the `DistributeWhileIdle` field is set to `False` (only checked when pressing Start) then no Pokemon from the distribution folder will be given out at the specified link codes. At this point the only way to trigger a trade through the bot would be through Discord/Twitch/YouTube integration.
- To trade, use the `trade` command with your bot prefix along with either an attached pkm file or a Showdown set (set is generated using [santacrab2's Auto-Legality Mod](https://github.com/santacrab2/PKHeX-Plugins)). The bot will add you to the queue and give you a randomized code to trade to.
- Start searching at that code and once a trainer is found, the bot will trade the requested Pokemon to the trainer.
Here’s your text refined for readability and consistency, keeping the same structured style:
- If the `UseTradePartnerDetails` field is set to `True`, requested Pokémon will automatically receive the trade partner's details. These include OriginalTrainerName, OriginalTrainerGender, Trainer ID, Secret ID, Language, and GameVersion.
 - Partner details may not apply if the requested Pokémon is from a different generation or is a version-exclusive that cannot have the partner's GameVersion. Check the [Legality Settings](https://github.com/Manu098vm/ManuBot.NET/wiki/Legality) to force partner details (including GameVersion) and skip the check.
 - This feature does not work in Let’s Go Pikachu/Eevee, as RAM changes during trades are not reflected in-game.

## Auto-Legality Mod (ALM)
For further information on how to generate sets compatible with ALM to use with the Link Trade bot, refer to the following pages on the PKHeX-Plugins Wiki:
- [Getting Started with Auto-Legality Mod](https://github.com/santacrab2/PKHeX-Plugins/wiki/Getting-Started-with-Auto-Legality-Mod) for basic information on creating a set.
- [ALM Showdown Sets](https://github.com/santacrab2/PKHeX-Plugins/wiki/ALM-Showdown-Sets) for additional customizations.
    - ManuBot.NET currently supports `Ball:`, `Shiny:`, and `Language:` freely.
    - For custom Trainer Data inputs, `Operation > Legality > AllowTrainerDataOverride` must be toggled. This allows use of `OT:`, `TID:`, `SID:`, and `OTGender:`.
    - LA allows the use of `Alpha: Yes`.
	- Egg requests are possible via the use of `Egg: Yes`
    - Batch editor commands may be used if enabled under `Operation > Legality > AllowBatchCommands`. We won't cover the Batch Editor in further detail and recommend you read the [Batch Editor Guide](https://projectpokemon.org/tutorials/save-editing/using-pkhex/how-to-use-the-batch-editor-in-pkhex-r77/) to learn how to use it.
- [Using Custom Trainer Data](https://github.com/santacrab2/PKHeX-Plugins/wiki/Trainer-Data) to set default custom Trainer Data for yourself on a game-by-game basis. The configuration is the same except the `trainers` folder should be linked under `GeneratePathTrainerInfo` in ManuBot.NET. See the [Legality Settings](https://github.com/Manu098vm/ManuBot.NET/wiki/Legality#custom-trainer-data) page for more information.