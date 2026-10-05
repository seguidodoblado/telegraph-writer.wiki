# User Interface

## Menus

- **Archivo (File)**: New, Open and Save (also in the toolbar).
- **Telegra.ph**: Publish, Update and Open article in browser.
- **Tema (Theme)**: System, Light and Dark (see [Light and dark theme](#light-and-dark-theme)).
- **Ayuda (Help)**: About.

## Toolbar

New, Open, Save, Insert image and Settings, each with an icon and a label.

## Sidebar: My articles

- A search box filters your account's articles by title, in memory.
- Each row shows the title and its view count; clicking loads it into the editor (with a warning if there are
  unsaved changes).
- A connection indicator (colored dot + text) shows "Not configured" (no access token), "Not connected" (invalid
  token, with the reason in the status bar), or the name of the connected account.
- The account's total article count appears below the list.

## Editor

- A **title** field and a text editor for the Markdown, with line wrapping.
- A formatting toolbar above the editor: bold, italics, strikethrough, underline, heading (cycles
  H1/H2/normal), bulleted list, numbered list, quote, code and link. Each button applies the corresponding
  Markdown syntax to the selected text (or inserts it at the cursor).
- Three buttons under the editor: **Preview**, **Publish** (green) and **Update** (blue, disabled until the
  article is published).

## Preview panel

Turning on **Preview** opens a panel to the right of the editor (separated by a draggable divider) with the
article exactly as it will look on Telegra.ph: same typeface, same headings, bold, lists, quotes, images and
links. It updates shortly after each keystroke or a title change, without losing the scroll position. Links in
the panel open in the browser; the panel itself never navigates. If `gir1.2-webkit-6.0` isn't installed, the
button opens the same preview in the default browser instead.

## Settings dialog

Telegra.ph access token, a **Check connection** button, the folder where local drafts are saved (by default
`~/Telegra.ph`) and the interface **language** (System, Español or English). The language is applied by
restarting the app, which keeps the unsaved draft; "System" follows the desktop's language or `$LANGUAGE`.

## About dialog

The standard GNOME window: name, version, description, link to the repository, author, copyright, the third-party
services the app uses (Telegra.ph and Catbox) and the GPL-3.0-or-later license (GTK's predefined one, with the author as a link to the e-mail address).

## Light and dark theme

The **Theme** menu offers **System**, **Light** and **Dark**. Light and Dark switch to the sibling GTK theme of
whatever the system has, keeping the accent color; System follows the desktop's theme. The choice is saved in
`config.json` (`dark_mode`) and applied at startup, before the window is created. Since GTK doesn't repaint an
already-presented window on Cinnamon/Mint, switching themes restarts the app's process: the title, the unsaved
text and whether the preview panel was open are recovered automatically on restart.

In dark mode, buttons and menus use the icon theme's monochrome symbolic icons (the ones ending in `-symbolic`);
in light mode the usual colour icons are kept.

See also: [Usage Guide](en-01-5-usage-guide).
