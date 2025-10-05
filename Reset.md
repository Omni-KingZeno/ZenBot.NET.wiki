**This bot functions in Sword/Shield only.**

These are all routines that rely on resetting the game. Since the game is closed and reopened, you will need ldn_mitm. See [Bot Startup](https://github.com/Manu098vm/ManuBot.NET/wiki/Bot-Startup-Details) for information about this sysmodule.  

## Routines  
- Set **EncounteringType** to the Routine that you wish to run.

### Reset  
Presses A until a wild encounter. Use this for any Regi not named Regigigas, tree encounters, "strong spawns" (look up how to despawn and date skip), or that Impidimp in Glimwood Tangle.  

### Gift  
Any encounter where an NPC gives you a Pokémon or trades you a Pokémon. This checks for Box 1, Slot 1 to change, so if you are trading, put the Pokémon you want to trade in that slot, and if you are receiving a gift, leave it empty. You must have a full party and settings configured to automatically send Pokémon to box.

### Regigigas  
Reset mode but for Regigigas only.

### Eternatus  
This has a very specific setup for best efficiency.  
1. Bring only one or two Pokémon.
1. Start the fight against Eternatus, then faint the two Legendary Dogs and then Hop's Pokémon.
1. Do not defeat Eternatus. Instead, allow it to knock out all of your Pokémon, sending you to the Pokémon Center.
1. Travel from the Pokémon Center to the top of the tower again and position your character like in the example below. Be careful to not touch the stairs or the battle will begin.
1. Save your game once you are standing right in front of the stairs.  
    ![Eternatus Fight](https://user-images.githubusercontent.com/30205550/134954908-d6215537-b328-4737-b91f-7782fe253636.png)

### MotostokeGym  
For the three scripted encounters in the Motostoke Gym challenge. Presses UP, then checks the encounter. Save below the Pokémon.