# horus-solarized

A local OpenCode theme: the built-in default token tree with Solarized-derived
dark-mode hues. Light mode is unchanged from the OpenCode default.

Published at https://github.com/ambitiouztraders01-sudo/horus-solarized-theme

Basis: derivative work — token tree from OpenCode's built-in default theme,
dark palette derived from the Solarized color palette. Check the upstream
OpenCode and Solarized licenses before publishing or redistributing.

## Install

```bash
mkdir -p ~/.config/opencode/themes
cp horus-solarized.json ~/.config/opencode/themes/
```

Then set the theme name in `~/.config/opencode/cli.json`:

```json
{
  "theme": {
    "name": "horus-solarized"
  }
}
```

Restart OpenCode, then run `/themes` to select it.

To use it in one project only, put the JSON in that project's
`.opencode/themes/` directory instead of `~/.config/opencode/themes/`.

## Removal

1. Delete `~/.config/opencode/themes/horus-solarized.json`.
2. Change `theme.name` in `~/.config/opencode/cli.json` back to another theme
   (for example `solarized`).
