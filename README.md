# Campfire Embers

A home for reusable [Campfire](https://github.com/dougmaitelli/Campfire) Ember definitions.

Embers describe how Campfire installs, configures, and runs game servers.
Campfire’s **Browse official catalog** action discovers native definitions on the
`main` branch. Operators review and import individual files; no index is required.

## Repository layout

Each contributed Ember belongs in `embers/<slug>/`:

```text
embers/
  <slug>/
    ember.json
    README.md
```

Use a stable lowercase slug with hyphens. Keep the definition in `ember.json`
and document requirements, configuration, ports, and installation steps in its
adjacent README. Directories are added with their first definition.

## Compatibility

Definitions must use Campfire's native Ember schema. The
authoritative format and validation rules currently live in Campfire's
[`Ember` model](https://github.com/dougmaitelli/Campfire/blob/master/backend/internal/shared/model/ember.go).

Browse the [game folders](embers/) for each game's settings, ports, save paths and upstream credits. Embers using Windows Steam depots still run on Linux, with the Campfire Proton runtime image.

Custom-script installers and most catalog runtimes use images maintained in
[campfire-images](https://github.com/dougmaitelli/campfire-images). Minecraft (Paper) uses the official Eclipse Temurin Java 21 runtime. Publish those
GHCR packages with public visibility before importing these definitions. Runtime
images use direct startup mode: Spark renders the command, and the image performs
only runtime setup (including a virtual display for Proton), not game updates. SteamCMD installations use Campfire's separately
published managed installer (`steamcmd:latest`).

The moving `latest` tags receive tested rebuilds; importing an updated definition
does not by itself restart existing servers. When changing runtime images, test each game’s startup and saves
on a copy of the server volume before switching the live server.

### Testing a Wine-to-Proton migration

Before switching a live Enshrouded, Abiotic Factor or V Rising server, stop it and
back up the full game volume and its current definition/configuration. Test a fresh
install and a separate copy of the existing volume on a Linux/amd64 Spark. Use the
new Ember's Proton image **and** startup command; remove any old `wine` startup
override. Leave `.wine` intact: the Proton image initializes a separate `.proton`
prefix. Do not clean-reinstall the existing volume.

For each test, join with a client, check the expected world and settings, make a
save, stop gracefully, restart and rejoin to verify that the save persisted. If the
copy fails, keep the original server on its previous definition, image and volume.

See [CONTRIBUTING.md](CONTRIBUTING.md) before adding a definition.
