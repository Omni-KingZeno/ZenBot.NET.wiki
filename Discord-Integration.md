Discord integration requires configuration in the Hub for it to be functional in a server.

## Creating a Discord Bot
1. Create a new Discord Application and Bot for your server on Discord's [Developer Portal](https://discord.com/developers).  

2. Under the Installation tab, select only ``Guild Install`` and make sure the Install Link is ``None``.  

    <img width="985" height="405" alt="image" src="https://github.com/user-attachments/assets/b9198ced-b0f0-4595-8591-12ac19ce921a" />

3. Under the Bot tab, make your bot private to prevent other people from inviting it to their servers and using your Switch.
    - Under Privileged Gateway Intents, enable ``Presence Intent``, ``Server Members Intent``, and ``Message Content Intent`` under the same tab.
    - The Token can be obtained by clicking "Reset Token" on this page.    

    <img width="998" height="673" alt="image" src="https://github.com/user-attachments/assets/7387b20e-0d10-4395-839a-141f81a828ff" />


4. To invite the Bot to your server, you must generate an OAuth2 URL with the correct permissions.  Click on the OAuth2 tab in the sidebar, click URL Generator, select ``bot`` under "Scopes," and grant your bot permissions. You will need only these permissions:
    - Manage Messages (deletes a user's message to hide their trade code, for privacy)
    - Send Messages
    - Read Message History
    - Attach Files (if ``convert`` is used to create a PKM file)
    - Embed Links (for the neat embeds such as in ``$stats``)

    <img width="998" height="947" alt="image" src="https://github.com/user-attachments/assets/6e66ced4-db41-43f0-b1c3-82380a448eeb" />

5. Use the generated URL at the bottom to invite your bot to a server. **Do not grant other permissions, especially admin; this is unsafe.**

   <img width="847" height="154" alt="image" src="https://github.com/user-attachments/assets/a7582559-3964-4ef0-9baa-351d9ab84037" />

    Again:  
    **DO NOT GIVE YOUR BOT ADMINISTRATOR. IT WILL NOT FIX THE PROBLEM AND CAUSES MORE PROBLEMS.**  
    **DO NOT GIVE YOUR BOT ADMINISTRATOR. IT WILL NOT FIX THE PROBLEM AND CAUSES MORE PROBLEMS.**  
    **DO NOT GIVE YOUR BOT ADMINISTRATOR. IT WILL NOT FIX THE PROBLEM AND CAUSES MORE PROBLEMS.**  

## Adding Discord Integration to SysBot.NET
1. Once you have added your Discord bot to your server, paste your Bot Token into the program's Hub config. Do not share the token or other people will be able to access your Discord bot account.

2. **CLOSE THE PROGRAM AND OPEN IT AGAIN AFTER ADDING YOUR TOKEN TO THE CONFIG SETTINGS.**  

3. When you Start your bots via the GUI, the Discord bot will be launched. 

4. Configure the bot's settings on your server. If you only want it in a few specific channels, remove all the permissions on the bot's role itself and add the role to specific channels only. Ensure that you do not have any other roles that are restricting the bot's permissions (including the "everyone" role), and you enter any extra codes needed if you have 2FA enabled.

**NOTE**: Restarting the program will not retain the users that have joined the queue.

## Troubleshooting  
**I cannot see my bot user in my server.**  
Make sure that you are looking in a channel where it is not restricted. If it does not show up in `Server Settings > Members`, then you need to create a new invite URL and invite it.

**The bot user in my server is always offline, even when I start the program.**  
There is something wrong with your token. Go into the Discord dev portal, click `Reset Token`, copy the Token into SysBot.NET, and then close/reopen the program. Make sure the Token is still visible under `Integration > Discord > Token`. Do not run multiple instances of the program out of the same folder -- they will overwrite each others' configs.

**My bot user is online, but does not respond to commands.**  
Check the text logs in the `logs` folder where you have SysBot.exe.
- If you do not see your commands in the logs, then your bot does not have permission to see the channel where you are typing, or it does not recognize you due to missing intents. Giving it permissions in the dev portal is not enough if you have overridden them in your server.
    - Refer to the [Guide on Setting Up Permissions](https://support.discord.com/hc/en-us/articles/206029707-Setting-Up-Permissions-FAQ) to do this properly.
    - You can remove all roles from the channel and allow the `@everyone` role to have all the required bot permissions to see if the bot responds. Then slowly add your restrictions back.
    - Ensure that you have given it the correct intents (see the top of this page).
    - View the server as your bot role to be sure you can see in the channel and write in it.  
      ![image](https://user-images.githubusercontent.com/30205550/214197588-406fa356-badf-480f-8cef-50ee3698424d.png)

- If you do see your commands in the logs, then your bot does not have permission to respond in the channel. Again, see the above for how to add permissions to write in a channel.
- Under **ChannelWhitelist**, either whitelist the channels where you want the bot to have permission, or toggle `AllowIfEmpty` to true. You can use `$addchannel` in the channel to be added to have the program do this automatically.  
    ![image](https://user-images.githubusercontent.com/30205550/209473797-c60d5bf6-387e-4381-aa0f-363b3d1a27bc.png)

**My bot is not properly acknowledging users who have newly gained roles on Discord.**  
You do not have your intents set up correctly. Go back to the [Creating a Discord Bot](https://github.com/Manu098vm/ManuBot.NET/wiki/Discord-Integration/_edit#creating-a-discord-bot) section on this page to learn how to set the intents on your token.

## Settings

## Basic Settings 
- **CommandPrefix**: Used before all commands. Default is `$`. This can be set to multiple characters, e.g. `$dp` would change commands to `$dptrade`, `$dpclone`, etc.
- **ModuleBlacklist**: Add the names of any modules you do not want loaded. Separate multiple module names with commas. A full list is available under ``$help``.
- **BotGameStatus**: Displays the status of the bot as the game it is playing.
- **HelloResponse**: Customized response for ``$hi``.
- **StreamLink**: Link to be given for the ``$stream`` command.
- **DonationLink**: Link to be given for the ``$donate`` command.
- **ReturnPKMs**: If enabled, the bot will send users a PKM file in PMs when they interact with the trade bot functions.
- **BotColorStatusTradeOnly**: If enabled, the bot's presence status on Discord will only be based on Trade-type bots.
- **ConvertPKMToShowdownSet**: Toggles whether to reply with a Showdown Set whenever a PKM file is uploaded without a command.
- **ConvertPKMReplyAnyChannel**: Toggles whether to reply with a Showdown Set in any channel the bot can see, not just whitelisted ones.
- **ReplyCannotUseCommandInChannel**: If enabled, the bot will tell users when they cannot use a command. Otherwise, it will ignore them.
- **AsyncCommands**: Toggle to handle commands asynchronously or synchronously. Can be left alone.

### Role Settings  
![image](https://user-images.githubusercontent.com/30205550/135014897-ff67cb29-d3e1-4ab5-a87c-8dbbd9410ad5.png)  
These settings grant permissions to specific roles on Discord. Roles are case-sensitive and must be entered exactly. Comment and ID fields are unused.  
- **RoleCanTrade** / **RoleCanSeedCheck** / **RoleCanClone** / **RoleCanDump** / **RoleRemoteControl**: Allow certain roles to use these bot commands. If **AllowIfEmpty** is set to `true`, then all users have that permission if no roles are specified.
- **RoleSudo**: Gives a role admin powers over the bot. Should not be given out lightly as sudo users can cause damage by changing your bot configurations. Sudo users are treated like [Favored Users](https://github.com/Manu098vm/ManuBot.NET/wiki/Favored-Users).

### User Settings  
![image](https://user-images.githubusercontent.com/30205550/135013363-dd352760-fb52-4c0a-a6fb-4126a9f86fc3.png)  
These settings grant permissions to specific users on Discord. To get a Discord user ID, you need to be in Developer Mode and right-click a user's name to "Copy ID". Comment and Name fields can be used for notes and do not affect function.  
- **GlobalSudoList**: List of user IDs that have admin powers over the bot in all servers, all channels, everywhere. Turn on **AllowGlobalSudo** to enable this.
    - Users can be added with the ``$addsudo @user`` command or manually edited into the configuration.
    - Users can be removed with the ``$removesudo @user``.
- **UserBlacklist**: List of Discord user IDs that cannot trade with the bot.
    - Users can also be added with the ``$blacklist @user`` or ``$blacklistid #`` commands on Discord or manually added.
    - Users can be removed with the ``$unblacklist @user`` and ``$unblacklistid #``.
    - A list of Discord users can be viewed with ``$blacklistsummary``.
- **Trade > BannedIDs**: List of Nintendo IDs that cannot trade with the bot. This does not use the Discord user ID.
    - Refer to the [Trade Abuse](https://github.com/Manu098vm/ManuBot.NET/wiki/Trade-Abuse-Monitoring) section for more details.

### Channel Settings  
![image](https://user-images.githubusercontent.com/30205550/135015162-0ab09efc-06fd-4eb9-88e1-0a3ab9bcd621.png)  
These settings whitelist specific Discord channels by ID for commands and logging. Channel IDs can be obtained in Developer Mode, or a channel can be added with the appropriate command. Comment and Name fields can be used for notes and do not affect function.  
- **ChannelWhitelist**: list of channel IDs where the bot acknowledges commands.
    - Channels can be whitelisted with ``$addchannel`` and removed with ``$removechannel``.
    - If **AllowIfEmpty** is set to ``true``, then the bot will acknowledge all commands in channels it can see.
- **LoggingChannels**: List of channel IDs where the bot posts its logs. If this is set to a public channel, users will be able to see link codes. Excessive logging will rate limit your bot for an hour. It is recommended to only use this feature if you are not at your PC and need to see what is happening.
    - Logging channels can be added with ``$loghere`` and removed with ``$logclear`` or ``$logclearall``.
- **TradeStartingChannels**: List of channel IDs where the bot announces trades by ticket number. Use this if you want to inform users of where they are in the queue so they do not have to constantly spam ``$qs``.
    - Trade Starting channels can be added with ``$starthere`` and removed with ``$startclear`` or ``$startclearall``.
- **EchoChannels**: List of channel IDs where the bot announces status changes (e.g. start, stop, idle, queue opening/closing), result matches for EncounterBot, raid start status for RaidBot, and trade abuse detection.
    - Echo channels can be added with ``$echohere`` and removed with ``$echoclear`` or ``$echolearall``
	
### Embed Settings
![embed](https://github.com/user-attachments/assets/7a4347fe-79c0-4090-a85f-ddf33d5ab912)

These settings are for showing an embed to display trade requests.
- **UseTradeEmbeds**: Toggles whether to display trade embeds for Discord trade requests. Set to None to disable embeds. ``TradeInitialize`` shows the embed when a user requests a Pokemon, while ``TradeComplete`` shows it only when the user completes the trade.
- **EmbedDisplayedInfo**: Customizable List of what information is displayed in the embed and in what order
- **UseAlternateLayout**: If true, the embed layout will resemble that of Koi's Tradecord embeds.
- **ForceEmbedLanguage**: Uses the PKM's language for the embed if set to None. Forces the selected language if one is specified.
- **UseGenderEmoji**: If true, use GenderEmojiCodes to show emojis for the Gender strings in the Discord embed.
- **GenderEmojiCodes**: List of emoji id codes for the gender strings in the discord embed.
  - Emojis must be named their matching gender followed by `GenderEmoji`. For example: `MaleGenderEmoji`
  - See the [below paragraph](https://github.com/Manu098vm/ManuBot.NET/wiki/Discord-Integration#Get-emoji-ID-codes) to know how to get emoji ID codes.
- **UseMoveEmoji**: If true, use TypesEmojiCodes to show emojis for the Move Type strings in the Discord embed.
- **MoveTypesEmojiCodes**: List of emoji ID codes for the Move Type strings in the discord embed.
  - All emojis must be named their matching type followed by `TypeEmoji`. For Example: `WaterTypeEmoji`. 
  - See the [below paragraph](https://github.com/Manu098vm/ManuBot.NET/wiki/Discord-Integration#Get-emoji-ID-codes) for how to get emoji ID codes.
- **UseTeraEmoji**: If true, use TypesEmojiCodes to show emojis for the Tera Type strings in the Discord embed.
- **TeraTypesEmojiCodes**: List of emoji ID codes for the Tera Type strings in the discord embed.
  - All emojis must be named their matching type followed by `TeraEmoji`. For Example: `WaterTeraEmoji`.
  - See the [below paragraph](https://github.com/Manu098vm/ManuBot.NET/wiki/Discord-Integration#Get-emoji-ID-codes) for how to get emoji ID codes.
- **ShowMovePP**: If true, show the move PP amount in the Discord embed.
- **ShowIVs**: If true, show the Pokémon IVs in the Discord embed.
- **ShowEVs**: If true, show the Pokémon EVs in the Discord embed.
- **UseAlternateLayout**: if true, an alternate embed layout will be applied.

#### Get emoji ID codes
- It is recommended to upload the emojis to the developer portal in order to save emoji space in your server. This also makes it simple to get your emoji code as it is displayed with the bots emoji in the emoji page in the developer portal.
- If you prefer to have them in a serevr, you can get the emoji code ID by typing a ``\`` followed by the emoji's name in a server that has the emoji, like ``\:emoji:``. After sending the message, the raw emoji will be replaced with its code, which looks like ``<:emoji:emoji_id>``, where the long string of numbers is the ID you need.

### Announcement Embed Settings
- **Header**: Supports markdown. Default is "# Announcement"
- **ImageURL**: URL to an image to be included with the announcement embed. If left empty, a default link is used.
- **ImageLocation**: Image can be in the Embed Thumbnail or Main body.
- **EmbedColor**: Choose your own custom color for the embed sidebar.

When setting things up (prior to hitting Start for the first time), it is recommended that you close the program afterwards so that your settings are saved -- don't kill the process (if running under a debugger like Visual Studio).