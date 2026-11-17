# Working on the PBU Köln website

The site is in German. README.md explains the structure; this file is how to write for it.

## Voice

- "Wir" as PBU Köln. Readers are addressed as "du" (students); the partner section addresses nobody directly, so it works for formal readers too.
- Serious and constructive: we work with institutions, not against them. No activist slogans, no exclamation marks, no moralising.
- The core idea runs through everything: change the institution, so that the plant-based choice becomes the easy one.
- Short sentences, concrete facts, no filler.

## Confidentiality

- Never mention target years (e.g. 2031), roadmap details, internal KStW numbers or what was said in KStW meetings.
- About meetings with the KStW, say what we brought, never what the KStW said or how it reacted.
- Our goal (fully plant-based Mensen) is stated as ours. The partnership is a separate fact; never write that the KStW is working towards 100%.
- Anything about the KStW starts as `freigabe: offen`. Only Florian sets `freigabe: ja`.
- Only the KStW is called a partner. Other organisations may be named as co-hosts of an event, never as partners.

## News posts

- One file per post in `_posts/YYYY-MM-DD-slug.md`, front matter as in README.md. The slug is German, lowercase, with hyphens.
- `zusammenfassung`: one or two sentences that make sense on their own (they are reused in the feed, on cards and on social media).
- 150–400 words, two or three `##` subheadings at most.
- A post written from a newsletter keeps the facts and drops the mail framing ("Hallo zusammen", sign-off).
- Notes to Florian go in `{% comment %} … {% endcomment %}`, never in HTML comments (those end up in the page source).

## Timeline

- `_data/timeline.yml`, oldest first. Title: one line, no full stop. Text: two to three sentences: what happened and why it matters.
- `bild_hinweis` says what photo belongs there.
