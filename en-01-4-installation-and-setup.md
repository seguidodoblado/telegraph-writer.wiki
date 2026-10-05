# Installation & Setup

## DEB package (recommended)

Download the `.deb` from the [latest release](https://github.com/seguidodoblado/telegraph-writer/releases) and
install it:

```bash
sudo apt install ./telegraph-writer_<version>_all.deb
```

The package installs the application in `/usr/share/telegraph-writer` and the launcher at `/usr/bin/telegraph-writer`.
`apt` installs `python3`, `python3-gi` and `gir1.2-gtk-4.0` (>= 4.12) by default, and **recommends**
`gir1.2-webkit-6.0` for the preview panel; without it the app still works, and the preview opens in the browser
instead. `apt install --no-install-recommends` skips it.

## Language

The language is chosen in **Settings → Language** (System, Español or English) and applied by restarting the app,
which keeps the unsaved draft. With "System" it follows the desktop's language or the `$LANGUAGE` variable, which
also lets you force it without changing the overall locale: Spanish, the language the code is written in, and, as
the only additional language for now, English.

```bash
LANGUAGE=en telegraph-writer   # installed; from source: LANGUAGE=en PYTHONPATH=src python3 -m telegraph_writer
```

If your language doesn't have a translation yet, the app shows up in Spanish (gettext leaves the text as-is when
it finds no catalog). Adding a language or a new string is explained in [`po/README.md`](https://github.com/seguidodoblado/telegraph-writer/blob/main/po/README.md) in the repository; in short:
`./i18n-extract.sh` regenerates the template and updates the `.po` files, translate them by hand, and
`./i18n-compile.sh` builds the `.mo` files (needs the `gettext` package: `sudo apt install gettext`).
`build-deb.sh` already calls `i18n-compile.sh`, so the package always ships the compiled translations.

## Development environment

System dependencies (Debian/Ubuntu/Mint):

```bash
sudo apt install python3 python3-gi gir1.2-gtk-4.0 gir1.2-webkit-6.0
```

Development dependencies (tests and style) go in a virtual environment that sees the system packages:

```bash
git clone https://github.com/seguidodoblado/telegraph-writer.git
cd telegraph-writer
python3 -m venv --system-site-packages .venv
.venv/bin/pip install pytest ruff
sh i18n-compile.sh   # builds the translations (needs gettext)
PYTHONPATH=src python3 -m telegraph_writer
```

The app has no Python dependencies beyond the standard library and PyGObject.

The code is also mirrored on [GitLab](https://gitlab.com/seguidodoblado/telegraph-writer).

## Telegra.ph access token

The app doesn't create accounts. If you don't have an access token yet, open in your browser (with your own
names):

```
https://api.telegra.ph/createAccount?short_name=YourName&author_name=YourName
```

and copy the `access_token` value from the JSON response. Then, in the app:

1. Open **Settings**.
2. Enter the access token.
3. Use **Check connection** to verify it's valid.
4. Optionally, choose a custom folder for local drafts (default `~/Telegra.ph`).
5. Save the settings.

The access token can modify the account's articles: don't share it or commit it to a repository. The app stores
it in `~/.config/telegraph-writer/config.json` with `0600` permissions (only your user can read or write the
file).

## Building the DEB package from source

```bash
./build-deb.sh
sudo apt install ../telegraph-writer_<version>_all.deb
```

The version is read from `debian/changelog`, the single source of truth: no constant needs editing in the code.

## Checks (for contributing)

```bash
.venv/bin/ruff check .
sh i18n-compile.sh && xvfb-run -a .venv/bin/pytest -q
./build-deb.sh && lintian --fail-on error ../telegraph-writer_*_all.deb
```

These are the same checks the CI runs (`ci.yml`: ruff and pytest; then the `.deb` and lintian). The tests cover the
functions that don't depend on the window (Markdown ↔ node conversion, themes, icons, preview, pagination,
settings and translations) and don't use the network; `xvfb-run` is only needed when a virtual display is
available for the tests that create GTK widgets. What does depend on the window (the WebKit panel, button
colours, dialogs) is checked by hand on screen, in both light and dark mode.

When a `vX.Y.Z` tag is pushed, `cd.yml` runs the CI first and, only if it passes, leaves a draft release with the
same `.deb` the CI built.

See also: [Usage Guide](en-01-5-usage-guide), [File Structure](en-01-6-file-structure).
