**Read the [Troubleshooting](https://github.com/kwsch/ManuBot.NET/wiki/Troubleshooting) section if you are having trouble running the program!**

Q: _Do I need custom firmware to run this?_    
A: Yes.

Q: _Do I need a hackable Nintendo Switch to run this?_    
A: Yes.

Q: _How do I know if my Nintendo Switch is hackable?_    
A: Try installing custom firmware: https://wi-fi-labs.github.io/switch-guide/. If custom firmware can be installed, then you're good to go!

Q: _Should I run this on EmuNAND to avoid a ban?_    
A: No, EmuNAND should stay offline always, and you do not need it for SysBot.NET. You should only perform online functions on SysNAND/SysCFW. Going online on both is a ban risk.

Q: _Do I need a legitimate copy of the game to run this?_    
A: Yes, pirated games will get your Switch banned. You should purchase the games and run legitimate copies online.

Q: _Can I use this on SM/USUM, XY/ORAS, etc?_    
A: No, this only works for Switch Pokémon games. If a specific bot type does not specify which games it works on, it works for all of these games. Otherwise, only specified games are supported.

Q: _How do I install this?_  
A: Download the latest commit ([link to download page](http://nightly.link/Manu098vm/ManuBot.NET/workflows/main/main/SysBot.Pokemon.WinForms.zip)), then extract and run the executable.

***

## General Program Usage
For best use of ZenBot.NET, we recommend a clean installation of Atmosphère on your SD card with as few extras as needed.
* Dock your joycons and disable all extra controllers. It is also acceptable to [disconnect all controllers entirely](https://www.nintendo.co.uk/Support/Nintendo-Switch/How-to-Delete-Pairing-from-a-Nintendo-Switch-Console-1471336.html) from the system menu.
* Ensure that your PC is on the same local network as your console without any VPN/DNS service running. If your router is dual banded, make sure your PC and console are on the same band. You should have a reliable Wi-Fi and internet connection as timing is important for these bots.
* Disable Sleep Mode for your console. Official instructions [here](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22353/~/how-to-change-the-sleep-mode-settings). Some games permit the use of the `AntiIdle` toggle which presses `B` periodically.
* Current requirements for Atmosphère, sys-botbase, and ldn_mitm:
    - **sys-botbase** or **usb-botbase** is required for ManuBot.NET to communicate with the Switch.
       - **sys-botbase**: Download the latest version of ``sys-botbase.zip`` from [Releases](https://github.com/olliz0r/sys-botbase/releases/latest) and extract the contents to the root of your SD card. Reboot your Switch afterwards.
       - **usb-botbase**: If you are unable to maintain a stable Wi-Fi connection, consider [usb-botbase](https://github.com/Manu098vm/ManuBot.NET/wiki/Configuring-a-new-USB-Connection) instead.
    - Latest version of [**Atmosphère**](https://github.com/Atmosphere-NX/Atmosphere/releases) and [**Hekate**](https://github.com/CTCaer/hekate/releases) are recommended. Follow their installation instructions.
    - SWSH only: this fork of [**ldn_mitm**](https://github.com/Lusamine/ldn_mitm/releases/latest) allows connecting to SWSH without being online. It is necessary for Raid Bot, a helpful feature to counteract softbans and disconnects in tradebots, and optional otherwise. It is unnecessary if you choose to run usb-botbase. Note that the [official release](https://github.com/spacemeowx2/ldn_mitm/releases/latest) is very slow to update and may not work for our applications.
* Disable any CFW-based RAM read/writing processes and cheats (e.g. via EdiZon or Checkpoint) that can shift your RAM. CaptureSight and Tesla are known to cause issues. Many layeredfs mods fall into this category.
* All of your files need to be somewhere accessible to the bot. Do not put your bot files in OneDrive or other cloud folders.

## Mode and Settings
* Mode can be changed in the "Hub" tab, under BotConfig -> Mode. The program must be restarted for mode changes to take effect
* All settings are store in the`config.json` file.
* To generate a `config.json` file, open the program once and close it. The file will be in the same folder as where your `SysBot.exe` is.
* All the settings should be edited in the GUI under the "Hub" tab. It is not recommended that you edit the `config.json` file, but if you must, do NOT do so with the program open. If done with the program open, upon closing, the program will overwrite any changes made.
* Compatible Modes are:
    - `0` for Let's Go Pikachu and Eevee
	- `1` for Sword and Shield
    - `2` for Brilliant Diamond and Shining Pearl
    - `3` for Legends: Arceus
    - `4` for Scarlet and Violet
    - `5` for Legends: Z-A
* If you did this correctly, the game should be displayed in the header like "(LGPE)", "(SWSH)", "(BDSP)", "(LA)", "(SV)", or "(LZA).
* You cannot mix bots from different games (e.g. both Sword and Shield can be on the same instance of the program, Sword and Brilliant Diamond cannot be on the same instance of the program). Run the bot for each game in a separate folder.
* Adding a bot type that is not supported for the current mode will result in an error message.

### Color Theme
* The GUI program supports different color theme modes. These can be changed in the "Hub" tab, under BotConfig -> ColorTheme.
* Available themes:

   - **Light** – Uses the classic SysBot.NET white theme

   - **Dark** – Uses the Windows 11 Dark Mode color palette

   - **System** – Switches between Light and Dark based on your Windows OS settings (Windows 10+)
* Dark Mode on older Windows versions is untested.

## In-Game Requirements  
Ensure the game is set up correctly:  
* Stand in the correct area for the bot you want to run. Certain considerations are listed on the associated Bot Wiki page.
* If you are trying to run a trade bot, ensure that you are able to trade online and have gone through the motions once to get rid of help prompts.
* Set your text speed to **Fast**. This is an in-game setting.
* Set your in-game PC to Box 1 for anything that is receiving Pokémon or trading.
* You should be standing in the overworld without any in-game menus open when starting the bot.
* Disable casual controls from the in-game Settings for SWSH.

## GUI Usage
1. Launch the executable (.exe). You will see a program pop up. The game should be in the header. This example has already had some SWSH bots added but not started:  

   ![Main Screen](https://github.com/user-attachments/assets/6dd738bc-cdc7-4e4b-b4ca-5c4ec67b7834)

1. Add Pokémon to the Hub's configured folders. The distribution,dump, and Giveaway folders will be automatically created. You can always change the settings to different folders from default.
1. Verify the Hub's settings. It is recommended that you change the default trade code settings to something unique! See the individual pages of this wiki for the bot you want to configure. This example is configured for LA mode.  

   ![Config](https://github.com/user-attachments/assets/20d0865f-4f19-4450-8005-3940fa054658)

1. For each bot, add the console’s IP address if using sys-botbase, or the USB port the console is connected to if using USB-botbase.
1. Click **Start** when ready. You should see trainer data appear and the lamp should turn green. If the lamp does not stay green, read the "Logs" at the top to see what errors occurred.  

   ![Running](https://github.com/user-attachments/assets/e521cd17-28f6-45a3-bda4-52bb6ffe8eaf)

1. Bots will run until **Stop** is pressed. **Idle** can be used to tell a trade bot to complete the current trade and then do nothing.
1. Close the program. The settings will be saved between sessions.
1. Note: Some settings can be changed during runtime, while others are only used during startup (high initialization cost).

**Note**: For clean stopping (finish current task) rather than an abrupt stopping, hold control or shift when clicking the Stop button. The bot will finish its current task, and go to the idle state. You can also right click a specific bot and choose "Idle". If you want to restart, do a regular Stop, then Start.

If anything here is not behaving as expected, refer to [Troubleshooting](https://github.com/Manu098vm/ManuBot.NET/wiki/Troubleshooting). Look at the Logs tab if you have errors. The program also creates text logs with more information in the `log` folder.