# Cleartax Design System — website

The Cleartax brand and design system documentation site: logo, colour, typography, icons, spacing, layout, motion, accessibility, voice, design tokens, illustrations, patterns and applications, with downloadable assets for each.

- **Live:** https://cleartax-b2b-design.github.io/cleartax-design-system-website/
- **Repository:** [cleartax-b2b-design/cleartax-design-system-website](https://github.com/cleartax-b2b-design/cleartax-design-system-website)
- **Current version:** v1.6 (the label lives in the sidebar, `brand-sub` in `index.html`)
- **Source of truth for values:** the Figma file *Cleartax | Design System - WIP*

---

## Project structure

```
design_system/
├── index.html          # the whole site: one <article class="view" id="view-<page>"> per page
├── css/style.css       # all styles
├── js/main.js          # routing, "On this page" rail, search, tabs, copy-to-clipboard, downloads
└── assets/
    ├── img/            # logos, Clarity AI set, guideline diagrams, misuse examples, illustrations, patterns
    ├── icons/          # icon library (SVG)
    ├── fonts/          # Inter Tight + Google Sans
    ├── applications/   # application / merch imagery
    ├── tokens/         # design token data
    ├── js/             # vendored libraries (GSAP)
    └── downloads/      # zips behind every "Download" button (logo, Clarity AI logo, icons,
                        # illustrations, patterns, typography, tokens, applications)
```

### How the site works

- **Pages:** each page is an `<article class="view" id="view-<slug>">` in `index.html`. The URL hash (`#logo`, `#typography`, …) decides which one is shown (`showView(slug)` in `main.js`).
- **"On this page" rail:** built automatically from every `.doc-block[id]` section that has an `<h2>`. Sections inside a hidden tab are left out.
- **Copy to clipboard:** any element with `data-copy="…"` copies its value when clicked.
- **Downloads:** `<a class="logo-dl" href="…" download>` links appear on hover over asset tiles.
- **Tabs:**
  - Typography uses `.type-tabs` / `.type-tab` / `.type-tabpane` (Desktop / Mobile).
  - The Logo page uses `.logo-tabs` / `.logo-tab` / `.logo-pane` (Cleartax / Clarity AI).
  - Both tab bars are sticky. While pinned, they show the section name and a hairline underneath.

## Preview locally

Open `index.html` directly in a browser. The token data is inlined, so it works from `file://` too.

For a server closer to production:

```bash
cd "Design system/design_system"
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deploy

GitHub Pages serves the `main` branch of the repository from its root, and every push to `main` redeploys within about a minute.

1. Clone the repository somewhere outside the Cleartax folder. This folder sits inside a different git repo.
2. Replace its contents with this folder. Leave out `*.bak` backups and `.DS_Store` files.
3. Keep the `.nojekyll` file in the repo root, so Pages serves the files as they are.
4. Commit and push to `main`, as a normal push (never a force push).
5. Check that the **pages-build-deployment** run under the repository's *Actions* tab succeeded.

---

## Changelog

### v1.6 — 17 December 2026 (published)

v1.6 replaced the v1.4 single-file build. It was the first release published since v1.4, so it includes everything built in between, plus the updates made on 15–17 December.

#### Updates made 15–17 December 2026

**Logo page: Cleartax / Clarity AI tabs**
- The Logo page is split into two tabs. **Cleartax** holds the existing logo guidelines, unchanged. **Clarity AI** is new.
- The Clarity AI tab was built from the Figma page *Logo | Clarity AI* and covers 14 sections:
  - Our logo
  - Four versions, one mark
  - Fixed artwork
  - Proportions
  - Room to breathe
  - Never too small
  - Logo palette
  - Approved colourways
  - Endorsed by cleartax
  - Lockup rules
  - The isotype
  - Favicon and app icon sizes
  - Logo don'ts
  - Colour don'ts
- All copy is verbatim from Figma.
- New assets, exported as SVG, are in `assets/img/clarity-ai/`:
  - 4 wordmarks: full colour, grayscale, white, black
  - 4 isotypes
  - 5 lockups: horizontal, horizontal white, and stacked left, centred and right
  - 6 guideline diagrams
  - 18 misuse examples
- New download: `assets/downloads/clarityai-logo.zip`, with 13 SVGs (wordmarks, isotypes and lockups).
- The "Logo Guidelines · Version 1.0 · December 2026" line was removed from the Clarity AI tab.
- Search finds the Logo page for "clarity", "clarityai" and "endorsed".

**Typography page: Mobile text styles** (from the Figma text styles)
- **Display** gained Desktop / Mobile tabs. Mobile shows:
  - XLarge 64/72, Large 40/44 and Small 36/40
  - Each in Bold, Medium and Semibold, with Figma's letter-spacing per weight
- **Paragraphs** gained Desktop / Mobile tabs. Mobile shows:
  - Large 16/24 (Regular and Medium)
  - Medium 14/20
  - Small 12/20 (Regular) and 12/18 (Medium, Semibold)
  - XSmall 10/18
  - Overline Large 12/18 and Overline Small 10/18, both uppercase with 1px tracking
- **Headings (Mobile):** the letter-spacing was corrected to match Figma:
  - −1px for Medium and Semibold at H1 Large to H4
  - −0.5px for Bold
  - 0px at H5 and H6
- **Labels** have no Mobile styles in Figma, so they are unchanged.

**Sticky tab bars**
- The Desktop / Mobile tab bars on the Typography page stay pinned to the top while you scroll through their section.
- While pinned, they show the section name (Display, Headings or Paragraphs) beside the pills.
- The Logo page's Cleartax / Clarity AI tabs use the same sticky style and show "Logo" when pinned.
- Switching tabs while scrolled down jumps to the top of the newly chosen content.

**Illustrations page**
- The illustration grids changed from an automatic 6-column layout to a fixed **4 columns**: 3 on tablet (≤1100px) and 2 on mobile (≤600px).
- The Pattern page grid, which uses the same component, is unchanged.

**Publishing**
- The site now ships as separate files: `index.html` + `css/` + `js/` + `assets/`. Before, it was one 13.9 MB HTML file with every asset embedded.
- `.nojekyll` was added to the repository.

#### Rebuilt between v1.4 and v1.6

- **Architecture:** v1.4's one long scrolling page with 15 sections became a multi-page site with:
  - a sidebar grouped into Get started, Foundations, Brand expression, Design tokens and Usage
  - hash routing
  - an "On this page" rail
  - search
  - click-to-copy tokens
  - per-page downloads
- **Status badges:** pages in progress are marked **WIP**: Brand Overview, Components, Icons, Illustrations, Pattern, Applications and Website Prototype. Photography and Expression are listed as **Upcoming**.
- **New pages:**
  - **At a Glance:** Browse the system, Principles
  - **Brand Overview:** Purpose, Brand Mission, Brand Vision, Brand Promise, Positioning Statement, Target Audience, Core Values, Brand Personality, Brand Attributes, Tone of Voice
  - **Spacing:** the scale, guidelines, best practices
  - **Shadows & blurs:** shadows, blurs, best practices
  - **Layout grids:** columns, gutters and margins, best practices
  - **Pattern:** line patterns and pattern styles, with downloads
  - **Website Prototype:** interactive prototype, what to look for, source of truth
  - **Design tokens**, split into Overview, Primitives, Semantics, Type tokens, Spacing, Border & radius, and Layout. The Overview covers what's in the set, three tiers, naming, formats in the bundle, and known gaps in the source.
- **Expanded pages:**
  - **Logo:** styles, construction, clearspace, logo colour in product, truncated logo for merch, truncated logo for favicon and icon, isotype, logo don'ts, logo colour don'ts
  - **Color:** core palette, the idea behind the palette, colour usage ratio, best practices, ramps, preferred colour pairings, colour pairings to avoid
  - **Typography:**
    - the rationale ("What we needed the type to do") and the families
    - Display, Headings (Desktop / Mobile), Paragraphs and Labels
    - typography in use, applied examples, accessible text pairings, best practices
  - **Icons:** library of 66 icons, guidelines, construction & metrics, best practices
  - **Components:** buttons (including destructive and sizes), form fields, badges, alerts, cards, tabs & pagination, breadcrumbs, tooltip
  - **Illustrations:** Styles 1–3 and the Live set of 53 illustrations
  - **Motion:** duration, easing, when to animate
  - **Accessibility:** colour accessibility, focus & interaction for developers, alt text for developers, best practices
  - **Voice:** principles, in practice
  - **Applications:** categories
- **No longer in the site:** the v1.4 *Shapes* ("Geometric shapes") and *Templates* sections.

### v1.5

There is no separate record of v1.5. It was never published to the repository. Whatever it contained is included in v1.6 above.

### v1.4 — 7 August 2026

- Added the Foundations, Components, Motion, Accessibility, Voice, Tokens and Templates pages.
- Built as a single self-contained HTML file (about 13.9 MB, every asset embedded), headed *Brand & Design System*. It had 15 sections on one scrolling page:
  - Cover
  - Logo ("Primary wordmark")
  - Color ("Core color palette")
  - Type ("Two families, one hierarchy")
  - Foundations ("Grid, spacing & structural tokens")
  - Shapes ("Geometric shapes")
  - Icons ("Clean, consistent line icons")
  - Components
  - Illustration ("Isometric, subtle accents")
  - Applications ("Where the system shows up")
  - Motion ("Purposeful, brief transitions")
  - Accessibility ("Built to be legible for everyone")
  - Voice ("Direct, confident, never jargon")
  - Tokens ("Design tokens")
  - Templates ("A page built from these tokens")
- The same file is kept at `Design system/Cleartax Design System.html`.

### Before v1.4 — initial build, 31 July – 4 August 2026

**31 July**
- First version of the Cleartax Design System page.
- Logo: both logos bundled into a single zip download.
- Typography: font download button added, with the Typography Style Guide PDF in the fonts download.
- Shapes, Components and Illustration pages hidden.
- Iconography: placeholder grid replaced with the real icons from `Design system/Icons/`, plus a download button.

**1 August**
- Color: usage chart redrawn as nested rounded rectangles, the lime box shrunk, the legend order swapped (indigo above lime), and spacing added above the 50% box.
- Applications: low-resolution lightbox images fixed, and a download-all button added, bundling Decks, Social, Sales assets and Merchandise into `applications.zip`.

**4 August**
- Color: usage-chart percentages updated to 50 / 25 / 15 / 10.
- Icons: the icon set replaced with the new set from `Design system/Icons/SVG/` (67 icons), then one stray icon removed (`Group 1814222727.svg`).

---

## Backups

These are in the folder but not deployed:

- `index.html.bak`, `css/style.css.bak` and `js/main.js.bak`: copies taken before the 15 December Logo page changes.
