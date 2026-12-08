# MOOA Beauty — mooabeauty.com

Static site for MOOA Classic lipstick. Hosted on Netlify (project `eclectic-froyo-347c11`,
domain mooabeauty.com). This repo is linked to that project: every push to `main`
deploys the live site.

## Files

| File | Page |
|---|---|
| `index.html` | Home (the page served at `/`) |
| `SiteHome.dc.html` | Home again, linked from the logo. **Keep it identical to `index.html`.** |
| `SiteClassic.dc.html` | The Classic |
| `SiteShades.dc.html` | Shades |
| `SiteFinder.dc.html` | Shade finder quiz |
| `SiteRitual.dc.html` | The ritual |
| `SiteStory.dc.html` | Our story |
| `SiteJournal.dc.html` | Journal |
| `SiteHelp.dc.html` | Help |
| `SiteWaitlist.dc.html` | Waitlist |
| `assets/` | Images, fonts, the page runtime and React (do not edit the `.js` files) |

Each page is plain HTML with inline styles: change text, links, colours and image
`src` directly in the file. Interactive parts (shade finder, waitlist, shade picker)
live in a `<script data-dc-script>` block inside the page that uses them.

## Run locally

```bash
python -m http.server 8130
# open http://127.0.0.1:8130/
```

Serve from this folder (asset paths start with `/assets/`).

## Publish a change

```bash
git add -A
git commit -m "describe the change"
git push
```

Netlify builds nothing (no build step) and publishes the files as they are, usually
within a minute. Each production deploy uses Netlify credits. To push without
deploying (for example a README edit), put `[skip netlify]` in the commit message.

## Known issues

- The waitlist form shows a thank-you message but does not store emails anywhere yet.
