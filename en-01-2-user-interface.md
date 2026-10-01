# User Interface

## Menus

- **Archivo (File)**: New, Open and Save (also in the toolbar).
- **Telegra.ph**: Publish, Update and Open article in browser.
- **Tema (Theme)**: Light and Dark (see [Light and dark theme](#light-and-dark-theme)).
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

Telegra.ph access token, a **Check connection** button, and the folder where local drafts are saved (by default
`~/Telegra.ph`).

## About dialog

The standard GNOME window: name, version, description, link to the repository, author, copyright, the third-party
services the app uses (Telegra.ph and Catbox) and the GPL-3 license note.

## Light and dark theme

The **Theme** menu switches between the light and dark sibling of whatever GTK theme the system has, keeping the
accent color. Since GTK doesn't repaint an already-presented window on Cinnamon/Mint, switching themes restarts
the app's process: the title, any unsaved text, and whether the preview panel was open are recovered automatically
on restart.

In dark mode, buttons and menus use the monochrome symbolic variants of the icon theme (the ones ending in
`-symbolic`); in light mode, the usual colour icons are kept. If there's no saved preference, the system theme is
followed on startup.

See also: [Usage Guide](en-01-5-usage-guide).
