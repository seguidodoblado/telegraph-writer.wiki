# Glossary

**Telegra.ph**
: Telegram's minimalist publishing platform ([telegra.ph](https://telegra.ph/)), with no traditional user
registration: each account is identified by an access token.

**Access token**
: A string that identifies a Telegra.ph account and allows creating and modifying its articles. Obtained via
`createAccount` and entered in **Settings**; the app doesn't create new accounts for you.

**Node**
: The unit the Telegra.ph API uses to represent an article's content (for example `h3`, `p`, `strong`, `img`).
Telegra.ph doesn't accept Markdown: it accepts a list of JSON nodes.

**Path**
: An article's short identifier on Telegra.ph (distinct from its public URL), used by `editPage` and `getPage`
to refer to it.

**Publish** / **Update**
: Publish creates a new article (`createPage`); it's blocked if the document already has a path or URL, to avoid
duplicates. Update applies changes to an already-existing article (`editPage`).

**Block**
: A top-level element of an article (a paragraph, a heading, a list, a quote, a code block…). When rebuilding the
Markdown of a loaded article, each block is separated from the next by a blank line.

**Preview**
: A panel (or a browser page, without WebKit) that shows the editor's Markdown converted into the same nodes that
would be sent to Telegra.ph when publishing, so you see it exactly as it's about to look.

**Catbox**
: External image hosting service ([catbox.moe](https://catbox.moe/)) used by **Insert image**, because Telegra.ph
has new image uploads disabled.

**Draft**
: A local Markdown copy of an article, saved as a `.md` file next to a `.telegraph.json` sidecar with its title,
path and URL, in the folder set in **Settings**.

**WebKitGTK / preview panel**
: The web rendering engine (`gir1.2-webkit-6.0`) used by the preview panel. It's a recommended dependency, not a
required one: without it, the preview opens in the browser.

**Symbolic icons**
: A monochrome variant of an icon (with the `-symbolic` suffix), used by the app in dark mode instead of the
colour icon, if the system's icon theme has it.

See also: [Technical Specifications](en-01-3-technical-specifications).
