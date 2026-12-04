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

The first definition is [Valheim Dedicated Server (SteamCMD)](embers/valheim/README.md).

See [CONTRIBUTING.md](CONTRIBUTING.md) before adding a definition.
