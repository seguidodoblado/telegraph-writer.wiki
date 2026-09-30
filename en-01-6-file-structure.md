# File Structure

## User data

| Path | Content |
|---|---|
| `~/.config/telegraph-writer/config.json` | Access token, drafts folder (`draft_dir`), theme preference (`dark_mode`) and, temporarily, the unsaved draft while the app restarts for a theme change (`_pending_session`). `0600` permissions. |
| `~/Telegra.ph/` (or the folder chosen in Settings) | Local drafts: one `.md` per article. |
| `~/Telegra.ph/<article>.telegraph.json` | That draft's metadata: title, Telegra.ph path and URL, if the article is already published. |

There are no other local paths: no article cache, no local copy of images (hosted on Catbox), no database. Every
thing else lives in the Telegra.ph account.

## Writing the configuration file

`config.json` is always written atomically (to a temporary file, which is then renamed), so it's never left
half-written if the app closes mid-write.

## Source code (repository)

Telegraph Writer is a single-file application, with no Python dependencies beyond the standard library:

```
telegraph-writer/
├── telegraph_writer.py     # The whole app: module-level functions + the TelegraphWriter(Gtk.Application) class
├── telegraph-writer.svg    # Launcher and About-dialog icon (when run from source)
├── tests/
│   └── test_telegraph_writer.py   # Unit tests for the module-level functions
├── debian/
│   ├── changelog                  # Single source of truth for the version
│   ├── telegraph-writer-launcher  # Wrapper installed at /usr/bin/telegraph-writer
│   └── telegraph-writer.desktop   # Desktop launcher
├── build-deb.sh             # Builds the .deb from debian/changelog
├── docs/screenshot.png      # Screenshot used in the README
├── LICENSE                  # GPL-3
└── CONTRIBUTING.md, CODE_OF_CONDUCT.md, SECURITY.md, SUPPORT.md
```

Inside `telegraph_writer.py`, the module-level functions (no dependency on the window, covered by the tests)
handle the Markdown ↔ node conversion, the preview, themes and icons, and access to the Telegra.ph and Catbox
APIs. The `TelegraphWriter(Gtk.Application)` class holds the window, the dialogs and the editing state.

## Generated files that aren't versioned

Per `.gitignore`: `.deb-stage/` (temporary build folder), the resulting package (`*.deb`), and
`__pycache__/`/`*.py[cod]`. The final `.deb` is published as a GitHub Release asset, not inside the repository.

See also: [Technical Specifications](en-01-3-technical-specifications).
