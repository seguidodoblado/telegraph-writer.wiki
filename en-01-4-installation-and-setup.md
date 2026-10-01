# Installation & Setup

## DEB package (recommended)

Download the `.deb` from the [latest release](https://github.com/seguidodoblado/telegraph-writer/releases) and
install it:

```bash
sudo apt install ./telegraph-writer_<version>_all.deb
```

`apt` installs `python3`, `python3-gi` and `gir1.2-gtk-4.0` (>= 4.12) by default, and **recommends**
`gir1.2-webkit-6.0` for the preview panel; without it the app still works, and the preview opens in the browser
instead. `apt install --no-install-recommends` skips it.

## Language

The app follows the system's language (or the `$LANGUAGE` variable, to force it without changing the overall
locale): Spanish, the language the code is written in, and, as the only additional language for now, English.

```bash
LANGUAGE=en python3 telegraph_writer.py   # or, installed: LANGUAGE=en telegraph-writer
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

No virtual environment or Python dependencies beyond the standard library: it runs directly.

```bash
git clone https://github.com/seguidodoblado/telegraph-writer.git
cd telegraph-writer
python3 telegraph_writer.py
```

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
python3 -m unittest discover -s tests
```

The tests cover the functions that don't depend on the window (Markdown ↔ node conversion, themes, icons,
preview, pagination…) and don't open a window or use the network. What does depend on the window (the WebKit
panel, button colours, dialogs) is checked by hand on screen, in both light and dark mode.

See also: [Usage Guide](en-01-5-usage-guide), [File Structure](en-01-6-file-structure).
