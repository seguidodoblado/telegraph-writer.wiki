# Usage Guide

## Create and publish an article

1. Use **New** to start (or keep typing if the window is already empty).
2. Write a **title** and the body in Markdown in the editor.
3. Turn on **Preview** to check how it will look before publishing.
4. Click **Publish**. If no access token is configured, the status bar says so; open **Settings**.
5. The article is published to your Telegra.ph account and shows up under **My articles**.

If the document already has a Telegra.ph path or URL (because it was just published or loaded from the sidebar),
**Publish** is blocked with a warning to avoid creating a duplicate: use **Update** instead.

## Edit an already-published article

1. Find it under **My articles** and click it; the Markdown is rebuilt in the editor.
2. Make your changes.
3. Click **Update** (only enabled once an article is published).

## Supported Markdown

Every line of text is a paragraph (blank lines are ignored while typing). Recognized syntax:

- headings: `# Title` (large) and `## Subtitle` (levels `###` to `######` also render as a subtitle, due to
  Telegra.ph's format limits);
- **bold** (`**…**`), *italics* (`*…*`), ~~strikethrough~~ (`~~…~~`), __underline__ (`__…__`), `code`
  (`` `…` ``), links (`[text](URL)`) and images (`![](URL)`); these can't be nested (a link inside bold
  text, for example);
- quotes (`> …`);
- bulleted (`-`, `*` or `+`) and numbered (`1.`) lists;
- code blocks fenced with ```` ``` ```` and horizontal rules (`---`).

Loading an article from the sidebar rebuilds the same Markdown, keeping links, bold, italics, strikethrough,
underline and heading levels.
Blocks are separated by a blank line (lines within the same list, quote or code block stay together); Telegra.ph
doesn't store the original's blank lines, so your exact layout isn't recovered. Publishing or updating again
produces the same blocks as before.

## Formatting toolbar

Above the editor there's a row of buttons that apply the corresponding Markdown syntax to the selected text
(or insert it at the cursor if nothing is selected): bold, italics, strikethrough, underline, heading (cycles
H1/H2/normal), bulleted list, numbered list, quote, code and link. It doesn't replace the text editor: it just
types the Markdown syntax for you.

## Preview

**Preview** shows or hides a panel next to the editor with the article exactly as it will look on Telegra.ph. It
updates while you type, also on a title change, and keeps the scroll position. Links open in the browser. Without
`gir1.2-webkit-6.0` installed, the button opens the preview in the browser instead.

## Insert an image

**Insert image** opens a file picker, uploads the chosen image (JPG, JPEG, PNG or GIF, under 200 MB) to Catbox
and adds its Markdown reference (`![](URL)`) at the cursor position.

## Local drafts

- **Save** creates a Markdown file and a `.telegraph.json` sidecar (with title, path and URL) in the folder set
  in **Settings** (default `~/Telegra.ph`).
- **Open** loads a Markdown draft together with its `.telegraph.json`, if present.
- Loading an article directly from Telegra.ph (sidebar) doesn't associate it with any local draft: **Save** will
  ask for a new filename.

## Unsaved changes

**New**, **Open** and loading an article from the sidebar warn before discarding unsaved changes ("There are
unsaved changes"); choose **Cancel** to go back to the editor, or **Discard changes** to continue.

## Quick diagnosis

- **The article list is empty**: no access token, nothing to load. With an incorrect token you'll see "Not
  connected" and the reason in the status bar.
- **The Update button is disabled**: the article isn't published yet; use **Publish**, or load an existing one
  from the sidebar.
- **"This article already exists on Telegra.ph"**: duplicate protection; use **Update**.

See [Troubleshooting](en-01-7-troubleshooting) for more cases.

See also: [User Interface](en-01-2-user-interface), [Technical Specifications](en-01-3-technical-specifications).
