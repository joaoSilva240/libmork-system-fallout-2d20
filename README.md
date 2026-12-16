# Libmork Fallout 2d20 plugin

Standalone pilot plugin for the Libmork host, authored for `@libmork/sdk` and `@libmork/plugin-kit`.

## Contents

- Manifest with Vault-Tec shield and Pip-Boy character themes, the Overseer font, compendium collections, and a user supplied Core Rulebook PDF slot.
- Fallout 2d20 rules, derived values, validators, origins, conditions, perk requirements, item catalog mapping, and Foundry pack import helpers.
- Initial character creation and sheet components, AP shield panel, combat dice/session log/skill tree/catalog slots, and local art assets.

This is an extraction checkpoint. Some legacy controls still need their full behavior ported and verified before the plugin can replace the bundled Fallout fallback in the host.

## Development

The Libmork host supports plugin installation and local plugin reload. The SDK and plugin-kit are not yet published to npm, so this repository cannot yet install its build dependencies from the public registry. Install those packages from their source or wait for their npm release before running standalone CI.

## Data and licensing

Commercial PDFs are user supplied and are not bundled. Image and font assets include their upstream attribution notices. Compendium seed entries use stable `sourceKey` values.

The host currently contains the Fallout PostgreSQL-to-MongoDB migration helper. A standalone migration command is still pending; the migration has not been run against production data.
