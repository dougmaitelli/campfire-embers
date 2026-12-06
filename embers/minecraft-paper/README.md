# Minecraft (Paper)

Runs [Paper](https://papermc.io/software/paper) **1.21.8 build 60** for Minecraft Java Edition on Eclipse Temurin Java 21. The installer fetches the JAR from PaperMC and verifies its SHA-256 before replacing `paper.jar`. Paper may download additional game files on first launch; allow outbound HTTPS. No Minecraft binaries or plugins are bundled with the Ember.

- **EULA:** Review the [Minecraft EULA](https://aka.ms/MinecraftEULA). Set `ACCEPT_EULA=true` only if you agree. It defaults to `false`; Paper will not host a game without acceptance.
- **Players and port:** `MAX_PLAYERS` defaults to `20`. Java clients connect on the mapped **25565/TCP** port. Other server settings can be edited in `server.properties`.
- **Resources:** Start with 4 GiB of container memory for a small server; world generation, plugins, and additional players may need more. The JVM heap can use up to 70% of container memory, leaving room for non-heap usage.
- **Optional Campfire integration:** Copy `Campfire.Minecraft.jar` into `plugins/`. If building `campfire-minecraft` from source, run `mvn verify` with Java 21 and use the shaded `target/campfire-minecraft-<version>.jar`, not `original-*.jar`. Enable **Game integration** for the server, and restart through Campfire. Players do not need a mod. Paper also runs without the plugin.
- **Worlds and backups:** The default Overworld, Nether, and End are `world/`, `world_nether/`, and `world_the_end/`. If you change `level-name` or add worlds, update the backup paths before relying on backups. Stop the server with `stop` to flush world data.
