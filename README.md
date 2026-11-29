# Jellyfin themes

Custom CSS themes for Jellyfin Web. Every theme is a single stylesheet that
works when pasted into **Custom CSS** — no build step.

| Theme | File | Base theme |
| --- | --- | --- |
| Midnight Blue 3.1 | [midnight-blue.css](midnight-blue.css) | Dark |
| Smoke Glass | [smoke-glass.css](smoke-glass.css) | Dark |
| Deep Blue Glass | [deep-blue-glass.css](deep-blue-glass.css) | Dark (verified with Jellyfin Web 12.4) |

## Installation

1. Open the theme file and copy its full contents
   (raw link: `https://raw.githubusercontent.com/Jandoer0/jellyfin-themes/main/<file>.css`).
2. In Jellyfin Web, open **Dashboard → Branding** for a server-wide theme, or
   **Settings → Display** to apply it to your own profile only.
3. Make sure the built-in theme is set to **Dark** in **Settings → Display → Theme**.
4. Paste the stylesheet into **Custom CSS**, save, and reload Jellyfin Web.
   If you already use custom CSS, keep a copy of it before replacing.

## Rollback

Delete the pasted CSS (or restore your previous stylesheet) and save, then
reload Jellyfin Web. Nothing else is stored on the server.

Custom CSS applies to clients that render Jellyfin Web. See
[Jellyfin's CSS customization guide](https://jellyfin.org/docs/general/clients/css-customization/).

## Deep Blue Glass

A deep navy take on Smoke Glass: dark blue surfaces, blue accents, glass
header/drawer/dialogs, 14px cards and a **modern outline icon style**.

What it changes:

- the palette and radii are set through Jellyfin's own `--jf-palette-*`,
  `--jf-shape-borderRadius` and `--jf-shadows-*` tokens, so MUI components and
  legacy views follow the theme together;
- icons are redrawn as outlines — both MUI SVG icons (`stroke`) and legacy
  Material Icons ligatures (`-webkit-text-stroke`); large placeholders and
  checkbox ticks keep their fill;
- the header stays transparent over an empty backdrop and turns into tinted
  glass as soon as content scrolls underneath it.

Enabled by: built-in **Dark** theme. No external fonts, images or `@import`,
so it works on a LAN without internet access.

Install: copy [deep-blue-glass.css](deep-blue-glass.css) into **Dashboard →
Branding → Custom CSS** (server-wide) or **Settings → Display → Custom CSS**
(one profile).

Rollback: remove the pasted CSS and save, then reload the web client.

### Compatibility

Verified against **Jellyfin Server 12.4.0** and the Jellyfin Web bundle shipped
with it (the same image as a 12.4 production server), Dark theme, Chromium
153, window sizes 1200×900 and 720×820.

Screens checked: login page, home, library grid, item details (including cast
and "More Like This"), user menu, settings menu, Display settings, metadata
editor with the media tree, search, side drawer on a narrow window, Quick
Connect and the video player OSD.

Not verified: modal form dialogs that were not opened during the check,
Dashboard screens (the dashboard route returned an application error in this
build), TV layout and remote-control navigation, touch layouts on phones and
tablets, and any Jellyfin Web version older than 12.4.

## License

[MIT](LICENSE)
