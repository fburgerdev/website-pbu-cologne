# PBU Köln website

The website of Plant-Based Universities Köln: our approach, a timeline of what we have done, news (the home of the newsletter), a section for partner organisations, and how to join.

Jekyll on GitHub Pages. GitHub builds the site itself on every push, so there is no build step for you; you edit Markdown and YAML files.

Live (once Pages is on): https://fburgerdev.github.io/website-pbu-cologne/

## Where things are

| What | File |
|---|---|
| Settings you change regularly (preview mode, contact, plenary, newsletter, funding note) | `_config.yml`, top block |
| Timeline "Was wir bisher gemacht haben" | `_data/timeline.yml` |
| News posts | `_posts/YYYY-MM-DD-slug.md` |
| Home page text | `index.html` |
| Impressum, Datenschutz | `impressum.md`, `datenschutz.md` |
| Look | `assets/css/site.css` |
| Photos | `assets/img/` (e.g. `assets/img/timeline/2026-07-16.jpg`) |

## Preview mode and approval

`vorschau: true` in `_config.yml` (the current state):

- search engines are kept out (`noindex`)
- a banner at the top says the page is a preview
- timeline entries and posts with `freigabe: offen` are shown with a yellow frame

Two more switches below it, both only for screenshots and showing the site to someone:

- `markierungen: false` hides the banner, the yellow frames and the "Freigabe offen" tags. Everything stays visible and stays out of search engines. Set it back to `true` to see what is still unapproved.
- `platzhalter: false` hides photo slots that have no photo yet instead of showing a labelled placeholder.

Every entry that touches the KStW is `freigabe: offen` until the KStW has seen it. Set an entry to `freigabe: ja` once it is cleared. When PBU has approved the site, set `vorschau: false`: everything still `offen` disappears from the page, the feed and `neuigkeiten.json`.

No target years, roadmap details or internal KStW numbers go on the site.

## Photos

Every image slot shows a labelled placeholder until it has a photo. Put the photo in `assets/img/` (JPG, about 1600 px wide is plenty) and set `bild:` and `bild_alt:` on the timeline entry or post, e.g.

```yaml
bild: /assets/img/timeline/2026-09-09.jpg
bild_alt: Der CO₂-Teller mit Waage am Stand der Nachhaltigkeitstage
```

Without a photo, a timeline entry or post shows an icon on a soft, blurred background made from our own photos: `motiv: handschlag` plus `motiv_bild: kstw`. Icons are the SVGs in `_includes/icons/` (Lucide style, add more there); backgrounds are in `assets/img/motiv/`. With `platzhalter: false` (see above), an entry with neither shows no image at all.

The plenary photo is set in `_config.yml` (`plenum: bild:`). The small photos under the newsletter are `_data/mitmachen.yml`, photos in `assets/img/mitmachen/`, two side by side.

Photos with people in them: ask the people before the site goes public.

## News and the newsletter

A post is one Markdown file in `_posts/`, named `YYYY-MM-DD-slug.md`:

```markdown
---
title: Wir sind offizieller Kooperationspartner des Kölner Studierendenwerks
zusammenfassung: Ein bis zwei Sätze. Erscheint auf den Karten, im Feed und beim Teilen.
bild: ""
bild_alt: ""
bild_hinweis: Was auf das Foto soll (nur für den Platzhalter)
freigabe: offen
---

Text in Markdown.
```

The site is the original; everything else is generated from it:

- `/feed.xml`: Atom feed of all released posts
- `/neuigkeiten.json`: the same as JSON (title, date, URL, summary, image, HTML), for reuse by AI or scripts

### Newsletter: what you need to set up (about 20 minutes)

The form on the site is built for **Brevo**: EU provider (Paris), free up to 300 mails a day and with unlimited contacts, double opt-in built in, and a data processing agreement as standard. Until it is connected, the form shows as disabled.

1. Create a free account at brevo.com (organisation: Plant-Based Universities Köln). Brevo has to approve the account for sending, which can take a day.
2. Contacts → Lists: create a list "Newsletter".
3. Contacts → Forms → Create a subscription form:
   - Fields: only email
   - List: "Newsletter"
   - **Double opt-in: on.** Choose or create the confirmation mail template (German).
   - Redirect after sign-up: `https://fburgerdev.github.io/website-pbu-cologne/newsletter/danke/`
   - Redirect after confirming: `https://fburgerdev.github.io/website-pbu-cologne/newsletter/bestaetigt/`
4. Share → "Embed": in the HTML code, find `<form ... action="https://....sibforms.com/serve/...">`. Copy that URL into `_config.yml` under `newsletter: action:`. Check that the email field's `name` is `EMAIL` (otherwise change `feld_email`).
5. Brevo account → Settings → sign the data processing agreement (Auftragsverarbeitungsvertrag) if Brevo asks for it.
6. Sign up yourself once to test the whole flow.

Sending a newsletter: write the post on the site first, then make a Brevo campaign from it with a link back to the post.

If you would rather keep it as simple as the hub: Formspree also works (it only collects addresses, so you'd send from your own mail and handle the confirmation yourself). Brevo is recommended because double opt-in is what makes a newsletter legally clean in Germany.

## Funding note

The Aktionsfonds Nachhaltigkeit requires its line and the Nachhaltigkeitsbüro logo on communication about the funded project. The line is in the footer (`foerderung:` in `_config.yml`). The logo: put the file in `assets/img/` and set `foerderung: logo:`.

## Hosting

Switch the site off: Settings → Pages → "Unpublish site" (or Source: None). Switch it on again the same way, `main` / `/ (root)`.

GitHub Pages from the `main` branch, root folder: Settings → Pages → Deploy from a branch → `main` / `/ (root)`.

Own domain later: set `url:` to the domain and `baseurl: ""` in `_config.yml`, add a `CNAME` file with the domain, and set up DNS as for the Animal Welfare Hub (four A records to GitHub, `www` as CNAME to `fburgerdev.github.io`). Change the two Brevo redirect URLs too.

## Local preview (optional)

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/website-pbu-cologne/

## Logo

`assets/img/pbu-pfeil.svg` is the yellow arrow from the official PBU logo (from plantbaseduniversities.org), without the lettering. The site is not yet approved by PBU, so the branding is kept light: the arrow plus "Köln".
