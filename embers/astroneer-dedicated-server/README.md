# Astroneer Dedicated Server

![Game icon](./art.webp)

Icon: [Astroneer on Steam](https://store.steampowered.com/app/361420/) · [Steam client icon](https://cdn.fastly.steamstatic.com/steamcommunity/public/images/apps/361420/4988749c9eac9dffec5ef052bec757b4d3aa2bf0.ico).

Set the externally reachable `PUBLIC_IP`, `OWNER_NAME`, and `OWNER_GUID` (Steam ID) before starting. The upstream Proton setup disables Unreal network encryption and requires matching client settings; see the [upstream client instructions](https://github.com/pelican-eggs/games-steamcmd/tree/main/astroneer#client-configuration). Use a trusted network or VPN.

Ports: 27000/UDP (Game). Save-data backups: `Astro/Saved`.

Adapted from the [Pelican Astroneer Dedicated Server Egg](https://hub.pelican.dev/eggs/astroneer-dedicated-server/download), credited to `melethainiel.aerin@gmail.com`. [Upstream MIT license](../../THIRD_PARTY_NOTICES.md).
