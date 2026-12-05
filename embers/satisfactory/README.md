# Satisfactory

![Game icon](./art.webp)

Artwork: [Satisfactory’s Steam library cover](https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/526870/8968499686cff74b539c70ca1b44d671562d63dc/library_capsule_2x.jpg), cropped to a square.

Use the in-game Server Manager to claim the server and set its administrator password on first startup. Publish both protocols for 7777 and TCP 8888; prefer matching host and container port numbers.

Ports: 7777/UDP (Game), 7777/TCP (Server Manager), 8888/TCP (Reliable messaging). Save-data backups: `.config/Epic/FactoryGame/Saved`, `FactoryGame/Saved/Config`.

Adapted from the [Pelican Satisfactory Egg](https://hub.pelican.dev/eggs/satisfactory/download), credited to `red_thirten@yahoo.com`. [Upstream MIT license](../../THIRD_PARTY_NOTICES.md).
