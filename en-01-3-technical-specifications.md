# Technical Specifications

## Telegra.ph API

All communication with Telegra.ph goes through a single entry point (`telegraph_api()`, in `telegraph.py`): POST requests encoded
as `application/x-www-form-urlencoded`, with a 30-second timeout. Five methods are used:

| Method | Use |
|---|---|
| `getAccountInfo` | Check the account and its `short_name` |
| `getPageList` | Load the account's articles (paginated, 200 at a time) |
| `getPage` | Load an article's content when opening it |
| `createPage` | Publish a new article |
| `editPage` | Update an already-published article |

`getPageList` returns at most 200 articles per request; `fetch_all_pages()` repeats it with an increasing
`offset` until it has gathered the account's total. The API validates the `ok` field of every response and turns
errors into readable exceptions.

## Markdown ↔ Telegra.ph conversion

Telegra.ph doesn't accept Markdown: it accepts a list of JSON nodes (`h3`, `h4`, `p`, `blockquote`, `ul`, `ol`,
`pre`, `hr`, and inside a paragraph `strong`, `em`, `code`, `a`, `img`). The conversion runs both ways, designed
so that loading an article and publishing it again doesn't lose structure:

- **Markdown → nodes**: every line of text is a paragraph; `#`/`##` are headings (Telegra.ph only supports two
  levels); `>` are quotes; `-`/`*`/`+` and `1.` are lists; fenced blocks between ```` ``` ```` aren't interpreted;
  `---` is a horizontal rule. Within a line, bold, italics, strikethrough (`~~…~~`), underline (`__…__`), code,
  links and images are recognized, without nested marks. Strikethrough and underline map directly to
  Telegra.ph's own `s` and `u` nodes.
- **Nodes → Markdown**: loading a remote article rebuilds the corresponding Markdown. Each block (paragraph,
  heading, list, quote, code…) is separated from the next by a blank line; lines within the same list, quote or
  code block stay together. Telegra.ph doesn't store the original article's blank lines — a paragraph separated
  by a blank line and one glued to the next are identical in its nodes — so the draft's exact original layout
  can't be recovered: this uniform rule is applied instead. Publishing that text again produces the same nodes as
  before.

## Preview panel (WebKitGTK)

The preview HTML is generated from the same nodes sent when publishing, so it matches the real result. The panel
is a `WebKit.WebView` with an ephemeral network session (no cookies or on-disk cache), created the first time the
preview is opened. Relevant details:

- **Content security**: the page carries a `Content-Security-Policy` header that blocks any script of its own and
  only allows `http(s)` images and inline styles.
- **Live update**: changes in the editor or the title wait 250 ms from the last keystroke before updating the
  panel. The first load uses `load_html()`; later ones replace `document.body.innerHTML` via JavaScript
  (`evaluate_javascript`), so the scroll position isn't lost.
- **Links**: intercepted and opened in the default browser; the panel never navigates away from the preview.
- **Without WebKit**: if the `WebKit 6.0` typelib isn't installed, the preview opens as an HTML page in the
  default browser instead, from a temporary file.

## Images via Catbox

Telegra.ph has new image uploads disabled. **Insert image** uploads the file to
[Catbox](https://catbox.moe/) with a `multipart/form-data` request (`reqtype=fileupload`), accepts JPG, JPEG,
PNG and GIF up to 200 MB, and the public URL it returns is inserted into the editor as `![](URL)`. Images are
hosted externally: they're not part of the local Markdown draft or of any backup the app makes.

## Light and dark theme

`theme_variant(name, dark)` (`ui/theming.py`) derives the sibling GTK theme from the system's XSETTINGS theme: with Linux Mint
themes it follows the `Mint-Y-Dark-<Accent>` convention; with any other it adds or strips the `-dark` suffix
(`Adwaita` ↔ `Adwaita-dark`). The choice has three states (`dark_mode`: `None` follows the system, `True` dark, `False` light) and is applied
before the window is created. Changing `gtk-theme-name` on the fly doesn't repaint an already-presented window on
Cinnamon/Mint, so switching themes **restarts the app's process**, first saving the current draft in the
configuration to recover it on startup.

Icons follow a separate rule: in dark mode the symbolic variant of each icon (`name-symbolic`) is used if the
icon theme has it, and if not, a symbolic equivalent from a fixed list; in light mode the usual colour icons are
used.

## Article format

Published or updated articles always use the nodes produced by the Markdown → Telegra.ph conversion. There's no
way to insert HTML or a node that Markdown can't express (embedded content, for example): any such node present
in a loaded article is lost the next time it's **updated**.

## Translations

The UI uses `gettext` (Python's standard library), with Spanish as the source language written directly in the
code: no `es` catalog is needed. `i18n.install()` (in `i18n/__init__.py`) binds the `telegraph-writer` domain to
the package's `i18n/` folder and is called once, at startup (`__main__.py`), before any text is built;
module-level constants can't be translated (they would be evaluated before that call), so every string is wrapped
in `_()`/`ngettext()` right where it's used, never in a module-level assignment. Catalogs are built with
`xgettext`/`msgfmt` from `po/*.po` (see [Installation & Setup](en-01-4-installation-and-setup) and
`po/README.md`); the compiled `.mo` isn't versioned.

**Language selector.** The language is chosen in Settings and saved in `config.json` (`language`: `es`, `en` or
absent for "System"). `__main__.py` turns it into `$LANGUAGE` before installing the translations; with "System" it
restores the original `$LANGUAGE`, which it saved the first time in `TELEGRAPH_WRITER_SYSTEM_LANGUAGE`. When it
changes, the app restarts with `subprocess.Popen(["/proc/self/exe", "-m", "telegraph_writer"])` and quits (an
`os.execv` would leave the D-Bus instance registered and the new process would exit without a window).

See also: [Troubleshooting](en-01-7-troubleshooting), [Glossary](en-01-8-glossary).
