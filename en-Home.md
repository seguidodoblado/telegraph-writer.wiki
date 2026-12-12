# Telegraph Writer

Desktop application (GTK 4 + PyGObject, interface in Spanish and English) to create, edit and publish articles on
[Telegra.ph](https://telegra.ph/) by writing Markdown.

---

## 🚀 Overview

**Telegraph Writer** is a Markdown editor for Telegra.ph: you write with a simple syntax, see the result in a
panel next to the editor exactly as it will be published, and publish or update the article with one button. It
also keeps a local Markdown copy of every draft. It's a personal tool, with no server of its own and no account
beyond your own Telegra.ph access token: everything lives on your machine except the article itself, which lives
on Telegra.ph.

---

## 🌟 Key features

- **Publish and update**: create new articles on your Telegra.ph account or apply changes to an already published
  one, without risking a duplicate.
- **Live preview**: a panel next to the editor (WebKit) shows the article exactly as it will look on Telegra.ph,
  and updates while you type.
- **Markdown essentials**: headings, bold, italics, strikethrough, underline, links, images, lists, quotes, code
  and horizontal rules, with a formatting toolbar above the editor.
- **Local drafts**: every article can be saved as a `.md` file on your machine, in addition to Telegra.ph.
- **Images**: uploads a local image to [Catbox](https://catbox.moe/) and inserts it into the article, since
  Telegra.ph has disabled new uploads.
- **Light and dark theme**, with the matching system icons in each.
- **Available in Spanish and English**: chosen in Settings (System, Español or English) or following the system's language (or `$LANGUAGE`); see
  [Installation & Setup](en-01-4-installation-and-setup).

---

## 📘 Documentation

1. [Product Description](en-01-1-product-description)
2. [User Interface](en-01-2-user-interface)
3. [Technical Specifications](en-01-3-technical-specifications)
4. [Installation & Setup](en-01-4-installation-and-setup)
5. [Usage Guide](en-01-5-usage-guide)
6. [File Structure](en-01-6-file-structure)
7. [Troubleshooting](en-01-7-troubleshooting)
8. [Glossary](en-01-8-glossary)
9. [Version History](en-01-9-version-history)

---

## 🛠️ Getting started

1. **Installation**: see [Installation & Setup](en-01-4-installation-and-setup).
2. **Basic usage**: see the [Usage Guide](en-01-5-usage-guide).
3. **Technical detail**: see [Technical Specifications](en-01-3-technical-specifications) for the Markdown ↔
   Telegra.ph conversion and the preview panel.

---

## 🤝 Contributing

This is a personal project, but the code is public. Bug reports and proposals can be opened as
[GitHub issues](https://github.com/seguidodoblado/telegraph-writer/issues); code is welcome as pull requests. See
`CONTRIBUTING.md` in the repository and the [privacy policy](https://github.com/seguidodoblado/telegraph-writer/blob/main/PRIVACY.md#-english).

---

## 📄 License

This project is distributed under the GNU General Public License, version 3 or later (`COPYING` in the repository).

---

## ❓ Need help?

1. Check [Troubleshooting](en-01-7-troubleshooting).
2. Review the [Glossary](en-01-8-glossary) for technical terms.
3. Open an issue in the repository if you can't find an answer.

---

## 📅 Version history

See [Version History](en-01-9-version-history) or `debian/changelog` in the repository.

---

**Last updated**: 2026-12-12
