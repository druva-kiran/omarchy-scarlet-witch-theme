# Scarlet Witch

A warm, dark scarlet theme for [Omarchy](https://omarchy.org): a rosewood
backdrop, a muted scarlet accent, and a desaturated palette that stays readable
over long sessions.

## Install

```bash
omarchy theme install https://github.com/druva-kiran/omarchy-scarlet-witch-theme.git
```

Or copy that URL and choose **Install > Style > Theme** from the Omarchy menu
(`Super + Space`). Remove it again with **Remove > Theme**.

## What's inside

- `colors.toml` — the palette
- `backgrounds/` — the theme's wallpapers; `01-scarlet-witch.webp` is the one
  Omarchy picks first on a fresh install
- `preview.png` — the image the theme picker shows

## Notes

Omarchy does not run Lua or application configs shipped by a theme installed
from a git repository. The active-border colour therefore comes from `accent`
in `colors.toml`, which renders the same `#cf6f6f` border.
