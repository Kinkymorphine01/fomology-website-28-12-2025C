# Fomology

**Discover early Web3 protocols and incentive programs.**

This repository holds the public website of Fomology. Fomology is an independent Web3 research and discovery project. It helps people find early airdrop and testnet opportunities, and it helps projects reach that audience.

- Live site: <https://www.fomology.xyz>
- Partner page: <https://www.fomology.xyz/cwfomo/>
- X: <https://x.com/FomologyHQ>
- Discord: <https://discord.gg/cjfzMt9crx>
- Linktree: <https://linktr.ee/Fomology>
- Instagram: <https://www.instagram.com/fomology.xyz>

---

## Contents

1. [What Fomology does and why](#what-fomology-does-and-why)
2. [What Fomology does not do](#what-fomology-does-not-do)
3. [Pages in this repository](#pages-in-this-repository)
4. [Task cards on the home page](#task-cards-on-the-home-page)
5. [Partner packages](#partner-packages)
6. [Repository structure](#repository-structure)
7. [Run the site locally](#run-the-site-locally)
8. [External requests](#external-requests)
9. [Styles and the Tailwind build](#styles-and-the-tailwind-build)
10. [Add a task card each month](#add-a-task-card-each-month)
11. [Deployment](#deployment)
12. [Search and AI discovery files](#search-and-ai-discovery-files)
13. [Brand and design tokens](#brand-and-design-tokens)
14. [Owner](#owner)
15. [Registration and compliance](#registration-and-compliance)
16. [Licence and reuse](#licence-and-reuse)

---

## What Fomology does and why

Most early Web3 programs are hard to find and hard to judge. Announcements are scattered, many campaigns are fake, and a new user cannot tell a real testnet from a scam page. Fomology exists to close that gap.

**We do three things:**

1. **Research early programs.** We study protocols, testnets and incentive campaigns before they reach mainstream attention. We read the documents, check the team and the product, and note the real effort each task needs.
2. **Publish a short, checked list.** Every program appears as one task card on the home page. Each card is a plain summary: what the program is, what you do, and what it may pay. Each card links to its own full guide page.
3. **Explain the risk.** Each guide states the cost in time and gas, and the chance that no token ever arrives. We teach users to keep a separate wallet, to never share a seed phrase, and to treat every campaign as research, not income.

**Why we do it this way:**

- **Access for beginners.** A person with no technical background can start with one card and one guide. No investment is needed to take part.
- **Honest information first.** We publish only programs we have checked. We mark a program "Inactive" when it stops being useful, instead of deleting it and hiding the record.
- **No false promises.** No one can guarantee an airdrop. We say what is known and what is not known.
- **A fair channel for early projects.** Small teams with a working MVP and no marketing budget can reach an audience that already looks for early programs, at a fixed and public price. See [Partner packages](#partner-packages).

**How Fomology earns money:** referral commissions from some sign-up links, and the fixed partner listing packages on the partner page. Referral links cost the user nothing. The partner page states that we do not sell paid endorsements, guarantees or user data.

---

## What Fomology does not do

- We do not give financial advice. The footer of every page says: *Not financial advice. Always do your own research.*
- We do not ask for seed phrases or private keys, and no guide tells a user to send funds to a person.
- We do not sell or share user data. The site has no login, no checkout and no advertising tags. The host adds its own page-speed script; see [External requests](#external-requests).
- We do not promise results to partners. Packages buy placement and announcements, not outcomes.
- We do not list a program only because it pays us.

---

## Pages in this repository

| Page | File | Purpose |
|---|---|---|
| Home | `index.html` | Hero, why Fomology, active task cards, FAQ, footer |
| Guides | `guides/index.html` | List of every protocol guide |
| Guide pages | `<program>/index.html` | One page per active card at the site root (`/<program>/`): breadcrumb, guide, referral link and code, FAQ, related guides |
| Partner | `cwfomo/index.html` | Partner pitch, three packages, why campaign managers choose Fomology, FAQ, contact |

Each page is one HTML file, a link to one compiled CSS file, and inline JavaScript for the menus, pop-ups, copy buttons, FAQ and smooth scroll. There is no framework and no server-side code.

The home page navigation links to the partner page as **For Projects** (header, phone menu and footer). On the partner page, **For Projects** jumps to the pricing section, and **Home** returns to the main page.

---

## Task cards on the home page

The home page shows 15 cards in `#tasks-container`, and the counter `#task-count` shows the same number. Cards at the time of writing (December 2026):

| Program | Status |
|---|---|
| EtherMail | Active |
| DeNet | Active |
| Interlink Labs | Active |
| Meta Earth | Active |
| Silencio | Active |
| Bondex | Active |
| Immutable X | Active |
| Gradient Network | Inactive |
| Billions Network | Active |
| Acurast | Active |
| Convallax | Active testnet |
| Raycash | Active |
| Bixberry | Active |
| Teneo Protocol | Active |
| Coming Soon… | Placeholder |

Each active card has a **View Details** link that opens its own guide page at `/<program>/` (for example `/ethermail/`). Guide pages link back to the home page for the shared resource pop-ups (Airdrop Guide, Crypto Basics, Security Tips, Terms & Conditions), using hash links such as `/#airdrop-guide`. The inactive card and the Coming Soon card stay disabled.

### FOMO Score

Every active card shows a FOMO Score from 1 to 5 stars. The score shows how strong we judge the chance and the effort, not a promise of payment. The score appears on the card and at the top of its guide page.

To change a score, edit the `fomoScores` object in the script of `index.html`. Use a key that matches the card `data-task` value, for example `bixberry: 5`. Use steps of 0.5. A card without a score in that object shows no stars.

---

## Partner packages

The partner page sells three fixed listings. Prices are stated in US dollars.

| Package | Price | Exposure | Made for |
|---|---|---|---|
| Starter Visibility | $199 | 7 days | Early-stage testnets and MVP launches |
| Growth Campaign | $349 | 14 days | Projects expanding awareness |
| Ecosystem Spotlight | $599 | 30 days | Mature testnets and growing ecosystems |

Each package includes a website listing or feature placement, a community announcement on Discord, and a clear exposure window. Growth adds a reminder and social amplification. Spotlight adds priority announcements, homepage feature placement and non-technical community sentiment feedback. Every package is applied for through Discord.

The same prices appear in the page description, in the `OfferCatalog` structured data and in `llms.txt`. If a price changes, change all four places.

---

## Repository structure

```
.
├── index.html                 Home page
├── cwfomo/
│   └── index.html             Partner page
├── privacy/
│   └── index.html             Standalone Privacy Policy (DPDP Act 2023 / DPDP Rules 2025)
├── assets/
│   ├── tailwind.css           Compiled Tailwind (commit this file)
│   ├── logo.png               Logo, 512 x 512
│   ├── logo-128.png           Logo used in both headers
│   ├── favicon-16x16.png
│   ├── favicon-32x32.png
│   ├── favicon-192.png
│   ├── apple-touch-icon.png
│   └── og-image.jpg           Share image, 1200 x 630
├── favicon.ico                Browser tab icon (16 + 32)
├── site.webmanifest           Install name, colours and icons
├── robots.txt                 Crawler rules and sitemap location
├── sitemap.xml                Two URLs, both live pages
├── llms.txt                   Short summary for AI assistants
└── README.md                  This file
```

The host publishes this folder as it is. No file is generated during a deploy.

---

## Run the site locally

Any static file server works. The site uses absolute paths such as `/assets/tailwind.css` and `/cwfomo/`, so open it through a server, not as a file.

```bash
npx --yes serve . -l 4173
# then open http://127.0.0.1:4173/
```

Bun users can run `bunx serve . -l 4173`. Python users can run `python -m http.server 4173`.

Check both pages after a change:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:4173/
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:4173/cwfomo/
```

Both must answer `200`.

---

## External requests

The site is almost self-contained. These requests leave it:

| Source | Where | Why |
|---|---|---|
| `fonts.googleapis.com`, `fonts.gstatic.com` | Both pages | Load the Orbitron heading font |
| `widgets.coingecko.com` | Home page | Live coin price marquee |
| `/.netlify/scripts/rum` | Both pages, added by Netlify | Host page-speed measurement (Core Web Vitals) |
| `x.com`, `discord.gg`, `instagram.com`, `linktr.ee` | Links only | Community links |

The two script tags are in the HTML. The Netlify script is added at the host, so it appears on the live site and not in this repository.

## Styles and the Tailwind build

The pages use Tailwind CSS version 3.4.17. The CSS is compiled ahead of time and committed, so the browser does not build styles at runtime and the site loads without a CDN call.

Rebuild it after any change to a class name in the HTML:

```bash
printf '@tailwind base;\n@tailwind components;\n@tailwind utilities;\n' > /tmp/input.css

npx --yes tailwindcss@3.4.17 \
  -i /tmp/input.css \
  -o assets/tailwind.css \
  --content "./index.html,./cwfomo/index.html,./guides/index.html,./*/index.html" \
  --minify
```

Rules:

- Run the command from the repository root.
- Commit `assets/tailwind.css` together with the HTML change.
- Custom classes such as `.card`, `.btn-primary`, `.modal` and `.nav-link` come from the inline `<style>` blocks in each page. They are not Tailwind utilities.
- Keep the layout as it is. Fomology updates the site by adding task cards and guide pages, not by redesigning sections.

---

## Add a task card each month

1. Copy one existing card block inside `#tasks-container` in `index.html`.
2. Change the program name, the tagline, the status label, the `data-task` value and the `href` (`/<program>/`). Add its score to the `fomoScores` object.
3. Copy an existing guide folder at the repository root (for example `ethermail/index.html`) to `<program>/index.html` and replace its content, title, description, canonical link, JSON-LD and FAQ. Add the new URL to `guides/index.html`, `sitemap.xml` and `llms.txt`.
4. Increase `#task-count` by one so the number matches the cards.
5. If you changed or added a class name, rebuild the CSS with the command above.
6. Open the page, click the new card, check the guide page, and check the browser console for errors.

Do not change the grid, the section order or the header and footer.

---

## Deployment

- Host: Netlify, connected to this GitHub repository.
- Branch: `main`.
- Build command: none.
- Publish directory: repository root.
- A push to `main` starts a new deploy. The current build appears in the Netlify **Deploys** tab.

Live address rules:

- `/` returns 200.
- `/cwfomo` redirects with 301 to `/cwfomo/`.
- Because of that redirect, every canonical link, sitemap entry, `og:url` and structured-data `@id` uses `/cwfomo/` with the trailing slash.
- Each guide is a real file at `<slug>/index.html`, so `/<slug>/` returns 200 with no rewrite and no SPA fallback. Unknown paths still return 404. Do not add a `/* /index.html 200` rule.
- `/<slug>` (no trailing slash) redirects with 301 to `/<slug>/`, the same as `/cwfomo`.
- All guide canonicals, sitemap entries and internal links use the trailing slash.

After a deploy, check the live page, not only the local copy: open `https://www.fomology.xyz/`, click **For Projects**, and confirm the partner page and its prices load.

---

## Search and AI discovery files

| File | What it does |
|---|---|
| `robots.txt` | Allows normal and AI crawlers, points to the sitemap |
| `sitemap.xml` | Lists `/`, `/guides/`, every guide page (`/<slug>/`) and `/cwfomo/` with a last-updated date |
| `llms.txt` | Markdown summary of the site for AI assistants, with the guide links |
| `site.webmanifest` | Name, colours and icons for installed use |
| `favicon.ico`, `assets/favicon-*.png`, `assets/apple-touch-icon.png` | Icons for browsers, phones and tabs |
| `assets/og-image.jpg` | Image shown when a page is shared (1200 x 630) |

Every page carries a canonical link, robots meta, Open Graph and Twitter card tags, theme colour, and JSON-LD structured data:

- Home: `Organization`, `WebSite`, `FAQPage` (6 questions).
- Guides index: `BreadcrumbList`, `CollectionPage` with an `ItemList` of the guides.
- Guide pages: `BreadcrumbList`, `HowTo` (the steps), `FAQPage` (4 questions).
- Partner: `Service` with an `OfferCatalog` of the three packages, `FAQPage`, `BreadcrumbList`.

Keep the text of the structured data equal to the visible text. Search engines treat a mismatch as spam.

---

## Brand and design tokens

| Item | Value |
|---|---|
| Page background | `#111827` (gray-900) |
| Card background | `rgba(31, 41, 55, 0.8)` |
| Accent purple | `#8A2BE2` |
| Accent pink | `#FF1493` |
| Gradient | orange-500 → purple-600 → pink-500 |
| Heading font | Orbitron, then Monoton, then sans-serif |
| Body font | System sans-serif stack |
| Corner radius | 8 px on cards, up to 24 px on feature panels |

The site is dark only. There is no light theme.

---

## Owner

Fomology is built and run by **Chetan Yolmo**, known online as **Kinkymorphine**.

- GitHub: <https://github.com/Kinkymorphine01>
- X (project): <https://x.com/FomologyHQ>
- Discord: <https://discord.gg/cjfzMt9crx> (Fomology server; the owner's handle is `kinkymorphine`)
- Linktree: <https://linktr.ee/Fomology>

The project is run independently. No fund, exchange or sponsor chooses the listings.

---

## Registration and compliance

- **Udyam Registration** — Fomology is registered under the Udyam scheme of the Ministry of Micro, Small and Medium Enterprises, Government of India. Registration number: `UDYAM-WB-18-0173937`.
- **Listing policy** — programs are listed only after review. A listing is not an endorsement, and no package promises a token, a price or a user count.
- **Advertising** — partner placements are marked as partner content. Referral links are disclosed in the FAQ under "How does Fomology make money?".
- **Privacy (DPDP Act 2023 and DPDP Rules 2025)** — the standalone notice is at `/privacy/` and is linked in the footer next to Terms & Conditions on every page. The site has no login, no sign-up form, no wallet connection, no cookies, no local storage, no analytics tag and no advertising tag. The only third-party script is the CoinGecko price widget (public market prices). Netlify adds its own page-speed script at the host. The site is strictly 18+.
- **Grievance Officer** — Chetan Yolmo (Founder, Fomology), fomologylabs@gmail.com. Data access, correction and erasure requests are answered within 90 days. Unresolved grievances can go to the Data Protection Board of India.
- **Partner contact** — the partner page lists X (@FomologyHQ), Telegram (@kinkymorphine) and email (fomologylabs@gmail.com) with a one-line privacy note. No on-site form collects data.
- **Risk notice** — the footer of both pages states: *Not financial advice. Always do your own research.*

For compliance or privacy questions, email fomologylabs@gmail.com.

---

## Licence and reuse

Copyright © 2025–2026 Fomology. All rights reserved.

The code, text, logo, images and task data in this repository belong to Fomology. Do not copy them into another site, product or dataset without written permission from the owner. The research summaries and guides are original work, and the logo is a brand mark.

If you find an error in a guide, report it in Discord. Corrections are welcome.
