# Rust

![Game icon](./art.webp)

Icon: [Rust on Steam](https://store.steampowered.com/app/252490/) · [Steam client icon, 256 px](https://cdn.fastly.steamstatic.com/steamcommunity/public/images/apps/252490/acf87ad23570b3c81f8c9cfc19544a07edd8b632.ico).

Choose the hostname, map seed, size and player limit, and supply a private `RCON_PASS` before deployment. Restrict WebRCON access to trusted administrators. This definition runs vanilla Rust, not Oxide or Carbon.

Ports: 28015/UDP (Game), 27017/UDP (Query), 28016/TCP (WebRCON), 28082/TCP (Rust+). Save-data backups: `server/rust`.

Adapted from the [Pelican Rust Egg](https://hub.pelican.dev/eggs/rust/download), credited to `panel@example.com`. [Upstream MIT license](../../THIRD_PARTY_NOTICES.md).
