**This bot functions in Sword/Shield only.**

This bot behaves similar to the Link Trade bot, scheduling a trading session with the bot (via Link Code).

* The bot will wait until the trade partner shows something, then will exit the trade.

Seed check results will be sent to the user in private DMs. The bot will show the seed and IV spreads for all 5 possible flawless IV counts. IV count = star level for promo dens, IV count = star count - 1 for regular dens (minimum 1 flawless IV).

## Settings
- **ShowAllZ3Results**: Return all seeds that match a Pokémon's EC, PID, and IV spread. In some cases, such as promoted 5 star raids, a Pokémon can match multiple seeds. The users will have to look up each one in an RNG calculator to figure out the correct one.
- **ResultDisplayMode**: Select from 3 modes. The bot will display all requested shiny frames and IVs for each one.
  - ClosestOnly: Return first shiny frame
  - FirstStarAndSquare: Return first star shiny and square shiny
  - FirstThree: Return first 3 shiny frames regardless of type