# Vietnamese for Orca

A Vietnamese language pack for Orca 1.4.283 and later.

**Maintainer:** dohaidang

## Installation

In Orca, open **Settings → Plugins → Add plugin → From a Git URL** and enter this repository URL. Enable the plugin after installation, then select **Use** on its detail page or choose **Tiếng Việt** under **Settings → Appearance → Language**.

## Coverage

Version 1.3.0 updates the language pack to the Orca 1.4.283 reference inventory, including native chat, bots, automation, accounts, settings, source control, and SSH workflows. Commands, URLs, technical names, and interpolation variables are preserved.

The inventory contains 23,774 translation keys: 6,956 keys were added and 1,187 obsolete or protected keys were removed compared with version 1.2.0. Product names, commands, file paths, and other technical literals intentionally remain unchanged.

Coverage is measured against the checked-in reference inventory, assembled from English resources, English defaults in the shipped application, and bundled language catalogs where no English default was available. Complete key coverage does not imply that every visible sentence in Orca is replaceable: protected security dialogs, extension content, and strings introduced in newer Orca versions can still use Orca's own text.

## Updating an existing installation

Update the plugin in **Settings → Plugins**, then select **Tiếng Việt** under **Settings → Appearance → Language**. If you installed a development folder, update that folder as well: a newer GitHub release does not replace a separate local development copy automatically.

Release ZIP files contain `orca-plugin.json`, `locales/vi-VN.json`, the README, and the license at the archive root. Extract the ZIP into your plugin directory and refresh plugins. Keep an existing working copy until the new package has been validated.

## Validation

With Node.js 22 or later, run:

```sh
node scripts/validate.mjs
```

The check verifies reference-key coverage, interpolation and template variables, inline code, URLs, markup tags, invalid keys, control characters, unexpected line breaks, length limits, and reviewed translations. When Orca is installed in the standard Windows location, it also checks the current protected-string policy. Set `ORCA_RESOURCES` to use another installation.

Before packaging, also run Orca's own validator:

```sh
orca plugin validate . --json
```

`reference/orca-1.4.283.json` records the source language of each reference string. `scripts/reviewed-translations.json` and `scripts/reviewed-source-translations.json` record key-specific and shared-text corrections that must not regress during a future update.

If you find an inaccurate translation, open an issue with a screenshot or the page name and the affected text.

## License

MIT License. See [LICENSE](LICENSE). Copyright © 2026 Đỗ Hải Đăng.
