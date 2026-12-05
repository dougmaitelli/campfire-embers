# V Rising

![Game icon](./art.webp)

Icon: [V Rising on Steam](https://store.steampowered.com/app/1604030/) · [Steam library cover](https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1604030/ca28e9f8487563163dfd25eb1f6d5e26bde87c18/library_capsule_2x.jpg), cropped to a square.

The save is named `world1`. Set `VR_NAME` and optionally `VR_PASSWORD`. The Windows server uses the Campfire Proton runtime. RCON is off by default; if you enable it, map a host TCP port to container port 25575.

Ports: 9876/UDP (Game), 9877/UDP (Query). Save-data backups: `save-data`.

Adapted from the [Pelican V Rising Egg](https://hub.pelican.dev/eggs/v-rising/download), credited to `red_thirten@yahoo.com`. [Upstream MIT license](../../THIRD_PARTY_NOTICES.md).
