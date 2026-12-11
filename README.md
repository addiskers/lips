# MOOA Beauty — mooabeauty.com

Static site for MOOA Classic lipstick. Hosted on Netlify (project `eclectic-froyo-347c11`,
domain mooabeauty.com). This repo is linked to that project: every push to `main`
deploys the live site.

## Current site (New website)

The home page (`index.html` = `NewHome.dc.html`) is the "New website" design from the canvas page
of that name. Its pages: `NewHome`, `NewShop`, `NewProduct`, `NewFinder`, `NewRituals`, `NewStory`,
`NewJournal`, `NewGifts`, `NewHelp`, `NewShipping`, plus the shop flow `ShopHome`, `ShopListing`,
`ShopProduct`, `ShopBag`, `ShopCheckout`, `ShopConfirmed`, `ShopAccount`, and the policy pages
`SiteCareers`, `SitePrivacy`, `SiteCookies`. The older `Site*` pages below are still published
because the shop pages link to some of them.

New pages keep their own Google Fonts `<link>` (more weights than the inlined fonts). Phone fixes
are marked `/* phone header fit */` (New pages) and `/* shop phone layout */` (Shop pages).

## Files (previous site)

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
| `SiteCareers.dc.html` | Careers (general application) |
| `SiteShipping.dc.html` | Shipping & returns |
| `SitePrivacy.dc.html` | Privacy policy |
| `SiteCookies.dc.html` | Cookie policy and cookie settings |
| `assets/` | Images, fonts, the page runtime and React (do not edit the `.js` files) |

Each page is plain HTML with inline styles: change text, links, colours and image
`src` directly in the file. Interactive parts (shade finder, waitlist, shade picker)
live in a `<script data-dc-script>` block inside the page that uses them.

## Phone layout

Every page carries the same responsive CSS in its `<helmet><style>` (marked `/* phone layout */`)
plus a `<details class="m-menu">` menu in the header. Under 1180px the header collapses to the
menu button; under 760px sections stack, headings shrink and grids drop to one or two columns.
Selectors match inline styles as the browser re-serialises them (for example `minmax(0px, 1fr)`),
so match on short fragments such as `repeat(3,`.

## Design source

The pages are exported from the MOOA design canvas
(https://claude.ai/artifact/DnrP5LQ3GhmqU7UaT8no68, page "Full site prototype").
Change the design there, then re-export; or edit the HTML here directly for small text fixes.

## Run locally

```bash
python -m http.server 8130
# open http://127.0.0.1:8130/
```

Serve from this folder (asset paths start with `/assets/`).

## Hosting

Netlify (project `eclectic-froyo-347c11`) is paused while its credits are used up. The free
alternative is GitHub Pages from this repo: `CNAME` holds the custom domain and `.nojekyll`
stops GitHub from processing the files. GitHub Pages needs the repo to be public and DNS at
Hostinger pointing at GitHub (A records 185.199.108.153, .109.153, .110.153, .111.153 and
`www` CNAME `addiskers.github.io`). Email (MX, SPF) stays on Hostinger.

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

- Footer and Our story show "Your photo" and "[Your name]" until the founder photo and name are added.
- Shipping, Privacy and Cookie pages contain [bracketed] details to fill in before launch.
- The cookie banner appears on the home page only; nothing on the site sets analytics or marketing cookies yet.
- The waitlist form shows a thank-you message but does not store emails anywhere yet.
