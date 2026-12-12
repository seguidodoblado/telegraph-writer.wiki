# Troubleshooting

## The article list is empty

With no access token there's nothing to load; the sidebar shows "Not configured" and clears the list (also if you
remove the token in **Settings**). With an incorrect token you'll see "Not connected" and the reason in the
status bar. Open **Settings**, enter the token and use **Check connection**.

## The Update button is disabled

The current article isn't published on Telegra.ph yet: use **Publish** to create it, or load an already-published
article from the sidebar if that's the one you meant to edit.

## "This article already exists on Telegra.ph"

This is the duplicate protection: it triggers when the document already has a Telegra.ph path or URL (because it
was published, loaded from the sidebar, or loaded from a local draft carrying that data). Use **Update** instead.

## It's slow to start with many articles

The list is fetched from Telegra.ph 200 at a time (`getPageList`), and the interface waits until it has gathered
every article in the account before showing them.

## Error uploading images

Catbox may reject the file; check the extension (JPG, JPEG, PNG or GIF), the size (under 200 MB) and the network
connection.

## Accents stay floating while typing

With IBus 1.5.29 and GTK4 the dead key is not committed and the accent stays as pre-edit text. If the session uses
`GTK_IM_MODULE=ibus`, the application switches it to `simple` (GTK's built-in input method) on startup. Accents, ñ,
Compose and keyboard layout switching keep working; inside the application you lose the IBus engines that compose
characters (Japanese, Chinese, Korean…).

## The preview opens in the browser instead of a panel

`gir1.2-webkit-6.0` is missing:

```bash
sudo apt install gir1.2-webkit-6.0
```

Without it the app still works fine: the preview opens as a page in the default browser instead.

## My blank lines disappear when loading an article

Telegra.ph doesn't store the original article's blank lines: a paragraph separated by a blank line and one glued
to the next are identical in its nodes. The editor rebuilds the Markdown with a single blank line between blocks;
this isn't a bug, it's a limitation of the format Telegra.ph uses. See [Technical
Specifications](en-01-3-technical-specifications).

## The theme doesn't change in the window that was already open

Expected: GTK doesn't repaint an already-presented window on Cinnamon/Mint when `gtk-theme-name` changes on the
fly, so the app restarts its process to apply the theme. The unsaved draft is recovered automatically on restart.

## The language doesn't change, or "System" shows another language

The language is applied on restart: after saving in **Settings**, the app closes and reopens by itself, keeping the
unsaved draft. With "System" it uses the desktop's language or `$LANGUAGE`; if you have `$LANGUAGE` set in your
environment, that value wins over the desktop's.

## Generic icon in the launcher

`telegraph-writer.svg` must be at `src/telegraph_writer/assets/` when running from source (in the installed
package the icon is registered in the system's icon theme, under `/usr/share/icons/hicolor/scalable/apps`).

## Other known limitations

- No tables, and no heading levels beyond two: limitations of Telegra.ph's node format, not of the editor.
- An article with content Markdown can't express (an `<iframe>` inserted from another editor, for example) loses
  it the next time Telegraph Writer **updates** it.
- Requests to Telegra.ph and Catbox are synchronous: while waiting for a response, the interface doesn't respond.

See also: [Technical Specifications](en-01-3-technical-specifications), [Glossary](en-01-8-glossary).
