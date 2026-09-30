# Product Description

## What it is

Telegraph Writer is a Linux desktop application (GTK 4 + PyGObject) that creates, edits and publishes articles on
[Telegra.ph](https://telegra.ph/), Telegram's minimalist publishing platform. It's meant for personal use: no
server of its own, no accounts created for you (it uses your own Telegra.ph access token), and local drafts live
on your own machine.

## Target audience

Anyone who publishes on Telegra.ph and wants to:

- Write in Markdown instead of Telegra.ph's own web editor.
- See the result before publishing, exactly as it will look.
- Keep a local, plain-text copy of every article.
- Manage several articles from one place, without opening the browser.

## Problem it solves

Telegra.ph's web editor doesn't support writing Markdown or keeping a draft outside the platform. Telegraph
Writer solves both:

- **Local Markdown editor**, with a small but sufficient syntax for an article (headings, emphasis, links,
  images, lists, quotes, code and horizontal rules).
- **Faithful preview**: the Markdown is converted into the same nodes the Telegra.ph API receives, so the preview
  panel shows exactly what's about to be published, not an approximation.
- **Publish and update** without leaving the app, with explicit protection against accidentally creating a
  duplicate article.

## What it does NOT do

- It's not a general-purpose Markdown editor: it only supports what Telegra.ph's nodes can represent (for
  example, no tables and no heading levels beyond two).
- It doesn't create Telegra.ph accounts or manage several at once: it uses a single access token.
- It doesn't upload images to Telegra.ph directly, because the service itself has that disabled; it uploads to
  Catbox instead.
- It doesn't automatically sync local drafts with remote articles: loading one rebuilds the Markdown from what's
  published, not the other way around.

See also: [Technical Specifications](en-01-3-technical-specifications), [Glossary](en-01-8-glossary).
