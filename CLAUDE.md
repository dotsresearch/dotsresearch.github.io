# CLAUDE.md — DOTS Lab website

Quarto website for **DOTS Lab** (Dynamics and Observations: Tropopause and
Satellites / 對流層頂與衛星探測實驗室), an atmospheric science group at
Chinese Culture University (PCCU), Taipei, led by Kai-Wei Chang (張凱威).

Published at <https://dotsresearch.github.io> from the `gh-pages` branch.

---

## 1. Layout: two Quarto projects, one output tree

```
.                     Chinese project  (_quarto.yml,     lang: zh-Hant) -> _site/
├── _en/              English project  (_en/_quarto.yml, lang: en)      -> _site/en/
├── files/            shared downloads: the PI's CV PDF, papers/ (root only)
├── images/           shared images    (root only — never duplicated into _en/)
│   ├── tools/        screenshots of live tools
│   └── people/       member photos
├── styles.scss       shared SCSS theme (root only)
├── publications.bib  shared bibliography (root only)
├── dots-lab.csl     shared citation style (root only)
├── build.ps1 / build.sh
└── _site/            build output (gitignored)
```

**Why two projects and not one?** A Quarto navbar is a *website-level*
setting — it cannot vary per subdirectory. One project therefore cannot give
the English pages an English navbar. Two sibling projects writing into one
output tree is what makes the bilingual navbar possible.

`_en/` starts with an underscore **on purpose**: Quarto unconditionally
ignores `_`-prefixed directories, so the root render can never pick up the
English sources. Do not rename it to `en/`.

## 2. Bilingual rule (the one that matters)

**Every content change must be made twice** — once in the root `.qmd` and
once in the matching `_en/*.qmd`. The two trees are mirrors:

| Chinese (default)  | English                |
| ------------------ | ---------------------- |
| `index.qmd`        | `_en/index.qmd`        |
| `research.qmd`     | `_en/research.qmd`     |
| `people.qmd`       | `_en/people.qmd`       |
| `publications.qmd` | `_en/publications.qmd` |

Keep the same headings, same section order, and the same `[TODO: ...]`
markers in both. If you add a page, add it to **both** trees *and* to both
navbars in `_quarto.yml` and `_en/_quarto.yml`.

Chinese is Traditional (zh-Hant), not Simplified.

**Do not remove the `language:` block in `_quarto.yml`.** Quarto keeps its
Traditional Chinese interface strings under the `zh-TW` locale, but pandoc
only recognises `zh-Hant` — setting `lang: zh-TW` makes pandoc warn on every
render, while `lang: zh-Hant` alone silently falls back to Quarto's
*Simplified* `zh` strings ("搜索", "已复制", "匹配的文档"). The block keeps
`lang: zh-Hant` and overrides the visible interface strings with the values
from Quarto's own `_language-zh-TW.yml`.

## 3. Shared assets — root only

`styles.scss`, `publications.bib`, `dots-lab.csl`, and `images/` exist
**once**, at the repo root. Never copy them into `_en/`. The English project
reaches them like this:

- theme → `theme: [cosmo, ../styles.scss]` (relative, in `_en/_quarto.yml`)
- bibliography → `bibliography: ../publications.bib` (relative)
- citation style → `csl: ../dots-lab.csl` (relative)
- images → `/images/...` (**site-absolute**, works from both trees)

Only the root `_quarto.yml` has `resources: [images/]`, which is what copies
`images/` into `_site/`.

## 4. Two footguns

**(a) Render order is mandatory.** Rendering the root project *cleans*
`_site/`, which deletes `_site/en`. So the root must be rendered **first**
and `_en` **second**. Always build with `./build.sh` (or `.\build.ps1`), never
with a bare `quarto render` followed by a publish — that ships a site with no
`/en/`.

**(b) The English → Chinese toggle must be `../`, not `/`.** Quarto resolves
a leading `/` against *the current project's* root, which for `_en/` is
`/en/` — so `href: /` would link the English site back to itself. The root →
English toggle is `href: /en/`, which is correct because the root project's
root is the site root.

The toggles are hardcoded navbar links; there is no Quarto i18n feature doing
this. They are styled in `styles.scss` by an attribute selector on `href`,
because Quarto navbar items accept no custom CSS class.

A small inline `<script>` in each `_quarto.yml`'s `include-in-header` keeps
the toggle on the matching page (`/people.html` ↔ `/en/people.html`) by
rewriting the toggle's href from `location.pathname`. It matches on the same
rendered hrefs as the CSS (`./en/`, `./../`). This depends on the two trees
having the same page filenames, which §2 already requires. The two copies of
the script must stay identical. Without JS the toggle falls back to the other
language's home page.

The favicon is a `<link rel="icon">` in the same header blocks, not
`website.favicon`. It follows the logo's path split: `/images/logo.svg` at the
root, `../images/logo.svg` in `_en/`. Both projects set `open-graph: true`
with a per-language `description`. There is no `og:image` yet, because link
previews need a raster image and the logo is SVG.

## 5. Build, preview, publish

```bash
./build.sh                 # or .\build.ps1 — renders BOTH languages into _site/
quarto preview             # Chinese only, live reload
quarto preview _en         # English only, live reload
```

`quarto preview` runs one project at a time, so the language toggle and the
absolute `/images/...` paths only resolve correctly against a full build.
To exercise the whole site, build and serve `_site/`:

```bash
./build.sh
npx --yes serve _site -l 8080        # -> http://localhost:8080
# or, with a real Python on PATH:  python -m http.server -d _site 8080
```

Publish (from a clean full build):

```bash
./build.sh
quarto publish gh-pages --no-render
```

`--no-render` is **required**. Without it Quarto renders only the root
project and publishes a site missing `/en/`.

## 6. How to add content

**A publication** — add a BibTeX entry to `publications.bib`. That is all.
Both publication pages use `nocite: '@*'`, which renders every entry in the
file, so neither `.qmd` needs editing and there is no per-language list to
keep in sync. Copy one of the existing entries as a template.

Submitted or in-review work goes in as `@unpublished` with a `note` saying
where it stands (`Manuscript submitted`, or, once a preprint is posted,
`EGUsphere preprint, in review for Atmos. Chem. Phys.`); move it to
`@article` once it is accepted. The note is printed in place of the journal
name.

An accepted paper that is not yet published goes in as `@article` with a
`journal` but no `volume` or `pages`. The style then prints it as
"*Atmos. Chem. Phys.*, in press" (AMS convention). Keep the preprint's
`doi`/`url` until the journal issues its own DOI, then add `volume` and `pages`
and swap the DOI. Check Crossref first: Copernicus final DOIs only exist once
the paper is published.

A paper written in Chinese is listed entirely in Chinese, on both pages (on
request): Chinese title, `author={{鍾佳慧、張凱威}}` as one double-braced string,
`langid={chinese}`, and a Chinese `note` or `journal`. `langid` is what makes
`dots-lab.csl` use full-width punctuation, so never set it on an English entry.

Two rules for entries, both explained in §9:

- **Write titles in sentence case** (AMS style), capitalising the first word
  after a colon.
- **Brace-protect proper nouns** — `{North American}`, `{Darwin}`,
  `{United States}`. Citeproc sentence-cases titles, so an unprotected proper
  noun renders lowercased ("north american monsoon"). Acronyms in caps (ERA5,
  UTLS) survive on their own.

Use AMS journal abbreviations in the `journal` field (`J. Atmos. Sci.`, not
`Journal of the Atmospheric Sciences`) — the style cannot abbreviate for you.

Give every published entry **both** `doi` and `url`, where `url` is just
`https://doi.org/` plus the DOI:

```
  doi={10.1175/JAS-D-21-0009.1},
  url={https://doi.org/10.1175/JAS-D-21-0009.1}
```

The redundancy is deliberate — see §9 for why the style prints `url` rather
than `doi`. Verify the DOI against Crossref rather than reconstructing it;
only Copernicus (`10.5194/acp-VOL-PAGE-YEAR`), MDPI
(`10.3390/<journal><vol><issue><article>`) and AGU (`10.1029/<article id>`)
are derivable, and AMS and Wiley DOIs are not. An `@unpublished` entry takes
both fields too **once its preprint is posted** — pointing at the preprint
DOI (`10.5194/egusphere-YEAR-NNNN` for EGUsphere), so the submitted paper
still ends in one clickable link. An entry with no preprint has neither.

**A paper's PDF** — put the file at `files/papers/<citekey>.pdf` and add one
field to its entry in `publications.bib`:

```
  annote={\href{../files/papers/chang2020influence.pdf}{PDF}}
```

`dots-lab.csl` prints it as "[PDF]" after the reference, on both pages. Keep
the `../`: the same string is rendered into both trees, and a leading `/`
would become `/en/files/` on the English page. On the Chinese page the extra
`..` is dropped at the domain root, so the link works on the served site but
not from a `file://` path.

**Check the publisher's terms before adding a file.** Everything in `files/`
is public after the next publish. Open-access papers (CC BY, such as ACP) are
fine; AGU and AMS papers have their own conditions for author copies. The 2021
J. Atmos. Sci. paper has only its DOI link on purpose, because AMS asks authors
to link to its copy rather than host the PDF.

**A person** — copy a `.person-card` block in `people.qmd` *and*
`_en/people.qmd`, inside the page's single `.people-grid`, PI first. There
are deliberately no section headings (removed on request): each person's
position goes in `.person-role`, under the name. A card holds, in order: an optional
`.person-photo` image, `.person-name`, `.person-role`, an optional
`.person-exp` (prior appointments, newest first), an optional
`.person-edu` (a plain markdown list, one degree per line, newest first), an
optional `.person-links`, and an optional `.person-bio`.

Put the photo in `images/people/` and reference it as
`/images/people/name.jpg`. Nobody has a photo yet, so both existing cards
carry their `<img>` line commented out — uncomment it once the file exists,
rather than leaving the page pointing at a missing image.

**The PI's CV** — a PDF at `files/cv-kai-wei-chang.pdf`, linked from the
PI card's `.person-links` on both people pages. To update it, copy the new
PDF over that file, keeping the filename so the link never changes, then
build and publish. The source is the Word file in `~/Dropbox/CV/`
(`cv_YYYYMMDD.docx`, exported to PDF from Word). `files/` is a root-only shared
asset like `images/`, copied into `_site/` by `resources:` in the root
`_quarto.yml`. The link paths differ on purpose: `/files/...` in
`people.qmd`, but `../files/...` in `_en/people.qmd`. Quarto rewrites a
leading `/` against the English project's root, which would give `/en/files/`.

**News** — there is deliberately no news section or news page. It was removed
from the home pages on request. Do not add one back unless asked.

**Gallery** — there is deliberately no gallery page. It was removed on
request. Do not add one back unless asked.

**A live tool** — a `.tool-card` in `research.qmd` *and* `_en/research.qmd`,
under the last section of each page (`## 線上工具（live tools）` /
`## Live tools`), not under a research theme: a screenshot, `.tool-name`,
and `.tool-desc`. The link to the running app is a navbar item in both
`_quarto.yml` files, not a `.tool-link` pill on the card (moved on request).
Screenshots go in `images/tools/`. The card is stacked, not two-column, so it
degrades to a text-only card while the screenshot is still missing — which is
why both `<a><img>` lines currently sit commented out. `.tool-desc` may hold
several paragraphs and bullet lists; `styles.scss` keeps the lists compact.

The one card today is **DOTS weather lab**, the group's own site with two
pages (ATMS retrievals and QG ω over Himawari-9). Its link is a **bare IP
with a self-signed certificate** (`https://140.137.32.73:8050/`), so visitors
get a browser interstitial before the app loads. Replacing it with a real
hostname is four URL edits: the navbar item in each `_quarto.yml`, and the
commented-out `<img>` link in each `research.qmd`.

**A research theme** — add a `##` section to `research.qmd` and
`_en/research.qmd`, and, if it should be featured, a matching
`.research-card` on both home pages. The home page can show a subset of
the research sections; the two home pages must still carry the same cards
as each other.

Give the section a short explicit anchor, the same in both trees
(`## 對流層頂摺疊（tropopause folds） {#folds}` / `## Tropopause folds {#folds}`),
because the auto-generated ids differ between languages. A card is a linked
title plus one sentence taken from the research text:
`### [Tropopause folds](research.qmd#folds)`. The link's `::after` stretches
over the whole card, so the entire card is clickable.

**Contact** — the home pages end with `## 聯絡我們` / `## Contact`: the PI's
email as a `mailto:` link, plus `[TODO: ...]` markers for the office and a
note for prospective students. Those markers sit inside HTML comments so
they stay off the live site; uncomment them in both trees once real details
are supplied.

## 7. Placeholder convention

Unwritten content is marked with a literal `[TODO: ...]` in the page text.
**Do not invent research descriptions, people, publications, titles, or
news.** Leave the marker until a human supplies real content.

List everything outstanding:

```bash
grep -rn "TODO" --include="*.qmd" --include="*.bib" .
```

Member details on both `people.qmd` pages were taken from the lab's Google
Site (<https://sites.google.com/view/dots-pccu>), a separate, older site under
the name **DOTS**. The English degree lines are translations of the Chinese
originals, so the official English department names are worth a check.
`_en/people.qmd` carries an HTML-comment TODO on 鍾佳慧's English given name:
only the initials `C.-H.` are confirmed, from the manuscript author list.

## 8. Design

`styles.scss` is a Bootstrap `cosmo` override with a `scss:defaults` block
(palette, type scale, navbar variables) and a `scss:rules` block (component
styles). The site is **black and white on purpose**, and its few colours
are drawn from a character who matters to the PI: a white jacket over a
black shirt, a slate-grey satin cravat, silver filigree, turquoise hair
fading to periwinkle at the tips, and crimson eyes. Keep that lineage in
mind before "tidying" any of these values.

Palette: black `#111111` (navbar, footer, home hero, which fades to
charcoal `#262626`), ink `#1a1a1a`, cravat-slate muted text `#5a636e`
(5.8:1 on paper — keep it ≥ 4.5:1), paper `#fafafa` with white cards,
cool rules `#d6dbe1`, silver `#c4cad1`. Links, pills, card edges and focus
rings are ink, not a colour; a link is marked by its underline. Type:
Inter + Noto Sans TC from Google Fonts, imported at the top of
`scss:defaults` — Noto Sans TC is what makes the Chinese pages render
properly, so keep it in the stack.

Colour appears in exactly these places, and nowhere else — never for
links, body text or fills:

- **The otter logo's swirl** — hair turquoise fading top-to-bottom into
  periwinkle, with an eye-crimson core.
- **The horizon line** (`$horizon`) under the navbar, under the home hero
  and on top of the footer: a 3px turquoise→periwinkle hair gradient
  (`$hair-line`) with a 1px silver hairline on its black side.
- **The crimson "eye" marks** (`@mixin eye-mark`): a slit-pupil lozenge
  before every `main h2` and before the hero eyebrow. Red stays rare; do
  not add more.
- **Silver** also underlines `main h2` and outlines the language toggle.

The logo was recoloured from the original blue-and-orange version (in git
history, before `3fc124f`) by a script that edits each path's fill: warm
greys and cream → neutral; orange → crimson; each blue path → a hue blended
from turquoise to periwinkle by the y of its starting point, keeping its
lightness. If the logo changes, update `$hair-turquoise`,
`$hair-periwinkle` and `$eye-crimson` to match.

Navbar and footer are black bookends, and cards may use a soft hover lift.
No heavy drop shadows. Both `_quarto.yml` files set
`navbar.background: dark` so search and the hamburger stay light on black.
Component classes: `.hero`, `.card-grid` +
`.research-card`, `.people-grid` + `.person-card` (with `.person-photo`,
`.person-name`, `.person-role`, `.person-exp`, `.person-edu`,
`.person-links`, `.person-bio`), `.tool-card` (with
`.tool-shot`, `.tool-name`, `.tool-desc`, `.tool-link`), `.cta-link`.

`.people-grid` deliberately uses a **capped** max track
(`minmax(min(260px, 100%), 380px)`), not `1fr`, which would stretch a lone
card across the page. Keep the cap at 380px or so: the browser counts columns
by it, and two 400px cards plus the gap do not fit the 799px page column, so
the cards would stack on a desktop. The cards
also set `word-break: keep-all` on the name, role, experience, and degree
list, because CSS otherwise breaks Chinese between any two characters and
splits an institution name mid-word. Glue the degree title (博士, 碩士,
學士) to the department with `&nbsp;` so it cannot wrap onto its own line. `.person-bio` is excluded on purpose: running
Chinese prose does need to break anywhere.

Note that a Pandoc fenced div wrapping a heading (`::: {.research-card}` with
a `###` inside) emits `<section class="level3 research-card">`, not a `<div>`.
The class still lands, so class selectors work — just avoid selectors that
assume a `div` element.

`index.qmd` uses `page-layout: full`, capped to 1080px in `styles.scss`,
with prose held to a 44rem measure. The other pages use Quarto's default
article layout.

## 9. Citation style

`dots-lab.csl` is a hand-written CSL 1.0 style implementing **American
Meteorological Society** reference format, used by both publications pages:

> Chang, K.-W., K. P. Bowman, L. W. Siu, and A. D. Rapp, 2021: Convective
> forcing of the North American monsoon anticyclone at intraseasonal and
> interannual time scales. *J. Atmos. Sci.*, **78**, 2941–2956.

Author, year, colon, sentence-case title, abbreviated italic journal, volume,
pages. AMS omits the issue number, so the CSL ignores `number` even though the
`.bib` still carries it. Seven or more authors collapse to "and Coauthors",
per AMS.

It departs from stock AMS in four deliberate ways:

1. **Sorted newest first** (`<key variable="issued" sort="descending"/>`),
   rather than alphabetically by author — alphabetical buries recent work.
2. **Submitted work sorts above published work of the same year** (the
   `submitted-first` macro) and prints its `note` field where the journal
   would go.
3. **The DOI is printed from the `url` variable, not `doi`.** Pandoc
   hyperlinks whatever the style renders here. Rendering `doi` with a
   `https://doi.org/` prefix puts that prefix *outside* the anchor, so only
   the identifier is clickable and underlined — it looks like a bug.
   Rendering `url`, which already holds the whole URL, gives one clean link.
   If an entry has no `url`, pandoc falls back to hyperlinking the *title*
   instead, which still works but makes that entry look different from the
   rest — so keep `url` on every published entry.
4. **An optional "[PDF]" link** follows the reference when the entry has an
   `annote` field (see §6).

If you swap in a stock AMS style from the CSL repository, all four behaviours
disappear and the page silently reorders.

### Keep the two languages rendering identically

References are English regardless of page language, but citeproc follows the
document's `lang`, so the Chinese page will quietly diverge unless two things
hold:

- The `<locale>` block in `dots-lab.csl` has **no `xml:lang` attribute**, so
  its terms apply to every locale. Without it the Chinese page renders 和 for
  "and", 等 for "and Coauthors", and `2941～2956` for page ranges.
- **Titles in `publications.bib` are stored in sentence case already**, with
  proper nouns brace-protected. Pandoc only sentence-cases titles for English
  documents, so a Title Case entry renders title-cased on the Chinese page and
  sentence-cased on the English one. AMS capitalises the first word after a
  colon — write it capitalised and brace-protected (`{A} 45-year ...`).

After changing the bibliography or the style, confirm the two agree:

```bash
diff <(awk '/id="ref-/{f=1} f' _site/publications.html    | sed 's/<[^>]*>//g' | grep -v '^\s*$') \
     <(awk '/id="ref-/{f=1} f' _site/en/publications.html | sed 's/<[^>]*>//g' | grep -v '^\s*$')
```
