# Version History

This is a summary of the main milestones. Full, version-by-version detail is in
[`CHANGELOG.md`](https://github.com/seguidodoblado/telegraph-writer/blob/main/CHANGELOG.md) and
[`debian/changelog`](https://github.com/seguidodoblado/telegraph-writer/blob/main/debian/changelog) in the
repository.

## Current version: 2.7.1 (2026-10-05)

## Main milestones

- **2.1.0–2.1.2** — First Debian package: desktop launcher, icon, and installation of the executable wrapper.
- **2.2.0** — Graphical style redesign (the earlier version ran on PySide6/Qt).
- **2.3.0** — Full migration to GTK4 and PyGObject.
- **2.3.1** — Stopped forcing the Adwaita theme on toggle; respects the system theme's accent color.
- **2.3.2** — Fixed switching back to the light theme: the process now restarts to apply the theme, deriving the
  light/dark variant of the system's Mint-Y theme to keep the accent color in both modes.
- **2.3.3** — Fixed the theme-switch restart in the installed package; keeps the panel icon.
- **2.4.0** — Fixed data loss when updating a loaded article (keeps inline formatting and heading levels), warns
  before discarding unsaved changes, paginates the article list, private configuration file, numbered lists,
  code blocks and horizontal rules, copyright and changelog shipped in the package.
- **2.4.1** — The preview renders the Markdown the way Telegra.ph does, instead of as plain text.
- **2.4.2** — Monochrome symbolic icons in dark mode (light mode keeps the colour icons).
- **2.4.3** — Loading an article from Telegra.ph now separates blocks with a blank line in the editor.
- **2.5.0** — The preview becomes a WebKit panel next to the editor, updating live while typing; **Publish**
  (green) and **Update** (blue) buttons, the latter disabled until the article is published.
- **2.5.1** — The About dialog is now the standard GNOME window.
- **2.6.0** — A Markdown formatting toolbar above the editor (bold, italics, strikethrough, underline,
  heading, lists, quote, code, link), ported from Bloguero; strikethrough and underline are new to the app's
  Markdown dialect, each with its own Telegra.ph node.
- **2.7.0** — The UI can be translated (`gettext`): Spanish stays the source language, with English added as
  the first translated language and real pluralization for counts (articles, views).
- **2.7.1** — Project standardisation: code in `src/telegraph_writer/` with the UI in `ui/`, `pytest` and `ruff`,
  CI and CD, language selector in Settings, System/Light/Dark theme, packaging under `/usr/share` with manual
  pages, GPL-3.0 or later license and Spanish and English documents (privacy policy included).

## Unreleased (on `main`)

- Fixed floating accents when typing with IBus 1.5.29 + GTK4 (switches the input method to `simple`).
- Automated UI tests (`tests/gui/`), run with their own X server and D-Bus session, in their own CI job.
- Bilingual community documents merged into a single file each (`CONTRIBUTING`, `PRIVACY`, `README`,
  `SECURITY`, `SUPPORT`), like `CODE_OF_CONDUCT.md` already was; the logo moves from the repository root to
  `src/telegraph_writer/assets/`. See
  [`CHANGELOG.md`](https://github.com/seguidodoblado/telegraph-writer/blob/main/CHANGELOG.md).

See also: [Troubleshooting](en-01-7-troubleshooting).
