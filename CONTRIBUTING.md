# Contributing Embers

Add each definition under `embers/<slug>/ember.json` with an adjacent README.
Set `updateUrl` to `https://raw.githubusercontent.com/dougmaitelli/campfire-embers/main/embers/<slug>/ember.json` so definitions imported from disk can also receive Ember update notices.
For optional game artwork, place a square `art.webp` in the same folder and set
`artUrl` to `https://raw.githubusercontent.com/dougmaitelli/campfire-embers/main/embers/<slug>/art.webp`.
Use art you have permission to redistribute, and include any required credits in the README.
Use native Ember schema and follow the current Campfire validation rules
linked from the repository README.

Before submitting a definition:

- Import it into Campfire and test installation, startup, readiness, and stopping.
- Run the server as a numeric non-root user and declare required container ports. Use `{{SERVER_PORT}}` for the primary listener and fixed container ports for secondary listeners. Leave host port selection to deployment mappings rather than exposing duplicate port variables.
- Document supported images, configuration variables, resource requirements,
  upstream sources, and any game-specific licensing or download requirements.
- Keep each game README focused on its settings, ports, save paths, and quirks. Leave general Campfire workflows to the Campfire user guide.
- Keep credentials, enrollment tokens, and private URLs out of definitions.
- Preserve attribution and verify permission to redistribute contributed material.
- Describe the Campfire version, image, and platform used for testing in the pull
  request.

Installer scripts execute commands and should be reviewed along with image
sources and download URLs. Review definition updates before applying them to
existing servers.

This repository does not yet provide automated validation. Contributions need
manual import and runtime verification until that tooling is added.
