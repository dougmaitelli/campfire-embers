# Valheim Dedicated Server (SteamCMD)

![Valheim icon](./art.webp)

Catalog icon from [Dashboard Icons](https://dashboardicons.com/icons/valheim). The [original longship illustration](./longship.webp) is also included as an alternative.

A vanilla Valheim dedicated server for Linux. Installation uses SteamCMD and does not need a Steam account.

Set `SERVER_NAME`, `WORLD`, and a private `PASSWORD` (at least five characters). Allocate UDP ports 2456 and 2457 and back up `.config/unity3d/IronGate/Valheim` under the server data directory. World files live in `worlds_local/` inside it. The server defaults to unlisted, Steam-only play. Set `ENABLE_CROSSPLAY=1` for PlayFab crossplay; once registered, the server prints a join code in its console. Set `PUBLIC_SERVER=1` separately to advertise the server in the public list. Restart after changing either setting.

`DIFFICULTY` selects a world preset. For example, `hard` passes `-preset hard` at startup. Valheim applies the whole preset, replacing previously configured world modifiers. The default (`world`) passes no preset and leaves those modifiers alone.

To update Valheim, choose **Update game files** in Campfire, then start the server. Updating the Ember definition does not update the game files.
