# Enshrouded

![Game icon](./art.webp)

Icon: [Enshrouded’s Steam client icon](https://cdn.fastly.steamstatic.com/steamcommunity/public/images/apps/1203620/b51ff4aa19722a1f3587b35f37f590a998f36a9a.ico).

Set `SRV_NAME` and `MAX_PLAYERS`. Leave `PLAYER_PASSWORD` empty so anyone can join the Players group, or set a password to restrict access. Manage additional groups in `enshrouded_server.json`. The Windows server uses the Campfire Proton runtime.

Port: 15637/UDP (`queryPort`, used to find the server). Save-data backups: `savegame`, `enshrouded_server.json`.

Adapted from the [Pelican Enshrouded Egg](https://hub.pelican.dev/eggs/enshrouded/download), credited to `vapokrocks@gmail.com`. [Upstream MIT license](../../THIRD_PARTY_NOTICES.md).
