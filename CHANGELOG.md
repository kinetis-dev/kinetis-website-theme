# Changelog

All notable changes to this theme. Versions follow semantic versioning: nav
changes and pydata-sphinx-theme bumps are minor, template or variable
removals are major.

## Unreleased

Landing pages can carry prose sections: `<section class="intro">` styles a
heading with its paragraphs and list as a readable text block between the
landing's cards. A patch: a CSS-only addition, with no nav, template or
variable change.

**Consumer impact:** none beyond the pin. Pages without an `intro` section
render unchanged; the website uses it for the home page's "What is
Kinetis?" sections.

Added:

- `kinetis-landing.css` ends with a theme additions section, for rules the
  static site's `style.css` never had. Its first rules style `.intro`: a
  centred 680px column, the heading in the text colour, the body in the
  muted colour at a reading line height, amber list markers, and
  `<strong>` and `<code>` to match the rest of the landing.
- `tests/test_landing_css.py` still re-derives the stylesheet from
  `tests/website-inputs/style.css`, now up to the additions section, and
  checks the additions on their own: every selector scoped to
  `.kinetis-landing`, no colour literal, and only variables the derived
  part defines.
- No golden changes: the sample landing carries no `intro` section.

## 0.7.1

The blog's sidebar reads as the docs sidebar of kinetis and vector-dev. A
patch: a CSS-only change to the website's blog pages, with no nav, template
or variable change.

**Consumer impact:** none beyond the pin. Only the website renders the blog
sidebar; kinetis and vector-dev build unchanged.

Changed:

- `kinetis.css` styles ablog's sidebar blocks (post card, recent posts,
  tags, categories, archives) as pydata's section navigation: headings at
  the caption size (`--pst-sidebar-font-size`) rather than
  `--pst-sidebar-header-font-size`, entries as muted links without an
  underline, padded and spaced as the docs entries, amber with the thick
  underline on hover. The tag cloud shows every tag at one size instead
  of ablog's 80% to 170% scale.
- The `website-blog-post` light and dark goldens are re-captured for this
  intended change; every other golden is unchanged.

## 0.7.0

Pagefind 1.6.0 for site-wide search: the contract in `docs/SEARCH.md` moves
from Pagefind 1.5.2 to 1.6.0 for all three kinetis.dev builds. Minor under
the rule above: no template, component, option or CSS variable is removed.
Every Pagefind behaviour the theme relies on was re-checked against 1.6.0's
shipped files.

**Consumer impact:** all three consumers move both Pagefind pins to
`pagefind[extended]==1.6.0` and `pagefind-bin-extended==1.6.0`, in the same
PR as the theme pin bump. kinetis and vector-dev also change
`sphinx>=8.0,<9` to `sphinx>=8.2,<10`, as 0.6.0 requires; consumers can
skip 0.6.0 and adopt 0.7.0 directly from 0.5.0. Sections on different
Pagefind versions do not merge each other's bundles (each page searches
only the sections on its own version, with a `console.warn` for each
skipped bundle), so deploy all three close together. See
`docs/CONSUMERS.md`, "Adopting 0.7.0".

Changed:

- `docs/SEARCH.md` pins Pagefind 1.6.0 and records the 1.6.0 behaviours
  the contract touches: `configureInstance` now applies to an instance
  that exists but has not loaded; the modal closes when a result is
  clicked; the shortcut badge is hidden on touch-only devices; a missing
  merged bundle still fails the whole instance, so the theme keeps probing.
- `kinetis-search.js` sets `placeholder="Search"` on both modal triggers.
  Pagefind 1.6.0 resolves the UI language before the first render, so its
  default trigger label (text and `aria-label`) became the lowercase
  keyboard hint "search"; 1.5.2 showed "Search". The header looks as in
  0.6.0.
- The sample projects and CI index with Pagefind 1.6.0. The search end to
  end test also checks the trigger labels, and that clicking the current
  page's own result closes the modal and returns focus to the trigger.
- Goldens unchanged: with the label kept, they match within tolerance.

## 0.6.0

Sphinx 9 and pydata-sphinx-theme 0.24.0. Minor under the rule above: a
pydata bump, with no template, component, option or CSS variable removed.

**Consumer impact:** kinetis and vector-dev pin `sphinx>=8.0,<9` themselves;
change it to `sphinx>=8.2,<10` in the pin-bump PR, or they stay on Sphinx 8.
On the CI's Python 3.12, pip resolves Sphinx 9.1 (9.2 needs Python 3.13).
The website changes only the pin. Bump in any order. sphinx-sitemap 2.9.0
and ablog 0.11.13 build under Sphinx 9 with `-W`; both emit a
`RemovedInSphinx11Warning`, which is not an error.

Changed:

- Requires `sphinx>=8.2,<10` (was `>=8.0,<9`) and pins
  `pydata-sphinx-theme==0.24.0` (was `0.23.0`). The floor follows pydata's.
- Font Awesome icons render from the icon font instead of inline SVG, so
  their antialiasing differs slightly. The docs prev/next chevrons sit about
  4 px differently.
- The blog's "next post" arrow is pydata's dark chevron, matching the docs
  pages, instead of Font Awesome's orange circled arrow: pydata 0.24.0's
  ablog styles now apply.
- The secondary sidebar's `<dialog>` takes `tabindex="-1"`, as pydata
  0.24.0's own does; the theme's `docs_toc` block copies it.
- Goldens re-captured.

## 0.5.0

Site-wide search. Every search box on every kinetis.dev page searches the
website, the blog, the Kinetis docs and the Vector docs at once, with
[Pagefind](https://pagefind.app/) 1.5.2 in place of each build's own Sphinx
search. `docs/SEARCH.md` is the contract. Minor under the rule above: no
template, component, option or CSS variable is removed.

**Consumer impact:** each consumer now indexes its build. All three add
`pagefind[extended]==1.5.2` and `pagefind-bin-extended==1.5.2` to the
requirements file that builds the site, and run
`python -m pagefind --site <output-dir>` in CI and in the deploy workflow,
right after `sphinx-build` and any step that removes files from the output,
and before the checks. The bundle lands at `<output-dir>/pagefind/` and
deploys with the build; URL guards must accept the new `pagefind/` files.
Keep `html_baseurl` set to the deployed URL: it decides each page's
section. A build that is not indexed renders no search UI. Bump kinetis and
vector-dev first, in either order, and the website last; until a section
deploys its bundle, the others search without it. See `docs/CONSUMERS.md`.

Added:

- `kinetis-search`, a `navbar_persistent` component: an empty placeholder
  that `kinetis-search.js` fills with Pagefind's Component UI, a modal
  trigger (icon only on narrow screens) and one modal with the input, a
  Section filter, the summary and results labelled with their section. The
  shortcut is Pagefind's Ctrl+K (⌘K on macOS).
- `kinetis-search.js`, deferred on every page. It probes the page's own
  bundle (`pagefind/` under the content root) and the three kinetis.dev
  bundles, `SEARCH_BUNDLES` in `nav.py`: `/pagefind/`, `/docs/pagefind/`
  and `/vector/docs/pagefind/`. It loads the UI from the first present one
  and merges every other present bundle of the same Pagefind version. A
  bundle of another version is skipped with a `console.warn`. With no
  bundle, no UI is inserted. A component stylesheet that fails to load is
  reported with a `console.warn`. No Pagefind file is vendored.
- Indexing markup: only pages that are source documents and not noindex
  carry `data-pagefind-body` (the article, or `.kinetis-landing` on landing
  pages), with `data-pagefind-filter` and `data-pagefind-meta`
  `section:Docs|Vector|Blog|Main` from the page's nav section. Their head
  has `<meta data-pagefind-meta="title[content]">` with the page title. 404,
  ablog's listings, `search`, `genindex` and `py-modindex` are not indexed.
- `search.html` overrides pydata's: same URL and `<title>`, the "Search" h1
  and `#search-results` in the main landmark, now with a full-page Pagefind
  search that runs `?q=`.
- `--kinetis-red` (`#DC2626`), used by `.bd-article h1` and every search
  focus ring, in light and dark mode.

Changed:

- `navbar_persistent` defaults to `["kinetis-search"]` (was
  `["search-button"]`) and `disable_search` to `True`, which removes
  pydata's search dialog. Either can still be overridden.
- `html_permalinks_icon` defaults to `<span data-pagefind-ignore>#</span>`,
  which renders the same `#`, when the consumer sets none.
- The theme's `extrahead` no longer loads `searchtools.js`,
  `language_data.js` and `searchindex.js` on every page. It still emits
  pydata's viewport, `color-scheme`, `docsearch:*` and
  `docbuild:last-update` metas. Sphinx still writes `searchindex.js`.
- The Component UI's `--pf-*` colours follow pydata's tokens on
  `html[data-theme]`, set for both modes, so the OS colour scheme never
  decides them.

## 0.4.0

The Vector nav item links to the Vector manual, `/vector/docs/`, on every
section. The website is removing its Vector landing page, so `/vector/`
will return 404, with no redirect. Minor under the rule above: the
navigation changes.

**Consumer impact:** none beyond the pin. No option, template or CSS
changes. Bump kinetis and vector-dev first, in either order, and the
website last: its 0.4.0 PR also deletes `/vector/`.

Changed:

- The Vector nav item links to `/vector/docs/` (was `/vector/`). Every
  `/vector/docs/...` page stays Vector. `active_section` is unchanged, so
  four paths that were Vector now belong to no item: `/vector/`,
  `/vector/index.html`, `/vector/x.html` and `/vector.html`. So does any
  other page under `/vector/` outside `/vector/docs/`. By the exact `.html`
  rule, `/vector/docs.html` is now Vector.

## 0.3.1

The primary sidebar remembers its scroll position per docs set. A patch:
a behaviour fix with no nav, template or variable change.

**Consumer impact:** none beyond the pin.

Fixed:

- pydata-sphinx-theme 0.23.0 keeps the sidebar's scroll position in
  `sessionStorage` under one fixed key, `sidebar-scroll-top`, and
  `sessionStorage` is per origin. `/docs/` and `/vector/docs/` on
  kinetis.dev shared that value, so a menu scrolled under one opened at the
  same offset under the other.

Added:

- `kinetis-sidebar-scroll.js`, loaded in the head on every page, neither
  deferred nor async, so it runs before pydata's deferred script. It keeps
  the value under `kinetis-sidebar-scroll-top:` plus the docs set's root
  path (`data-content_root`, else `DOCUMENTATION_OPTIONS.URL_ROOT`,
  resolved against the page URL). On load it copies that value into
  `sidebar-scroll-top`, or removes the key when the set has none, so the
  first view of a set scrolls its active link into view. On `beforeunload`,
  on pages with `.bd-docs-nav`, it saves `div.bd-sidebar`'s `scrollTop`.
  When `sessionStorage` throws, pydata behaves as before.

## 0.3.0

The navigation gains the Vector landing page and the blog, and every page,
landing and 404 pages included, now has the same header and the same
footer. Minor under the rule above: the navigation changes.

**Consumer impact:** landing pages now render pydata's footer with the
theme's `kinetis-footer`. A landing page body (`kinetis_template: landing`,
404 included) that still carries its own `<footer>` now shows two footers.
Remove the body's footer when bumping to 0.3.0. The website removes its
three (`/`, `/404` and `/vector/`) in the same PR that bumps its pin.

Added:

- A Blog nav item, `/blog/`. Every `/blog/...` page is Blog, and so is
  ablog's root listing `/blog.html`, by one exact rule: a path equal to an
  item's href without its trailing slash plus `.html`. It is no fuzzy
  match, so `/blogger.html` and `/docs-old/x.html` belong to no item.

Changed:

- The Vector nav item links to the Vector landing page, `/vector/` (was
  `/vector/docs/`). Every `/vector/docs/...` page stays Vector by the
  longest-prefix rule.
- `kinetis/landing.html` renders pydata's header at its default height, as
  on docs pages: the `--pst-header-height: 3rem` override is gone.
- `kinetis/landing.html` keeps pydata's footer, with
  `footer_start: ["kinetis-footer"]`, so landing and 404 pages show the same
  footer as docs pages. `kinetis-footer.html` is unchanged. Landing pages
  still have no article footer (prev/next).
- `kinetis-landing.css` drops the website's `footer` rules and their
  heading comment; the footer takes pydata's footer styling.
- `tests/sample-website/`'s landing and 404 bodies no longer carry a
  `<footer>`; the test fixtures in `tests/website-inputs/` are unchanged.
- The sample landing and 404 "Source on GitHub" tile links the organisation,
  `https://github.com/kinetis-dev/` (was `…/kinetis-dev/kinetis`), so every
  GitHub link on those pages is the organisation, as on docs pages.

## 0.2.0

What the website needs to become a Sphinx project: a landing template, a
404 page that works from any URL depth, directory URLs for `index` pages,
and noindex listings pruned from the sitemap. Docs consumers set none of the
new options, so their pages change only as listed under "Changed".

Added:

- `kinetis/landing.html`, selected by front matter `kinetis_template: landing`.
  pydata's header is rendered as a 3rem bar, followed by the page body inside
  `<div class="kinetis-landing" data-pagefind-body>` in pydata's single
  `<main>` landmark. The page has no sidebars, article chrome, prev/next or
  pydata footer, and its `<title>` is the page title with no suffix.
- `kinetis-landing.css`: the website's `style.css` scoped mechanically to
  `.kinetis-landing`, with dark mode keyed off `html[data-theme="dark"]` and
  the logo url at the bundled `logo.svg`. Only landing pages link it.
- 404 support: a `404.md` with `kinetis_template: landing`, rendered by
  sphinx-notfound-page with `notfound_urls_prefix = "/"`, gets absolute links
  to every asset. No separate template.
- `kinetis_index_as_directory`: canonical and `og:url` of `index` and
  `*/index` pages end at the directory. An `og:url` in front matter wins. The
  handler runs at priority 800, after sphinxext-opengraph.
- `kinetis_prune_sitemap`: a `build-finished` handler at priority 600, after
  sphinx-sitemap, drops noindex pages from `sitemap_filename` and, with
  `kinetis_index_as_directory`, rewrites `index` locs. It needs
  `sitemap_url_scheme = "{link}"`. It fails the build clearly when this
  build wrote no sitemap (an earlier build's file is deleted at
  `builder-inited`, so it is never pruned twice) and when a loc maps to no
  page of the build. The noindex set comes from the environment, so `-j`
  builds prune the same pages.
- ABlog hooks in `kinetis.css`: `.ablog-post` entries and ablog's sidebar
  templates, on the theme's tokens.
- `tests/sample-website/`, a kinetis.dev-shaped project with landing, 404,
  blog and pruned sitemap, built and asserted on in CI. The goldens harness
  covers it too: landing, 404 (from a nested missing URL) and a blog post,
  light and dark.

Changed:

- The header has no GitHub icon: `icon_links` defaults to `[]`, and
  `navbar-icon-links` is gone from `navbar_end`. The footer keeps GitHub
  (`https://github.com/kinetis-dev`).
- The footer's Packagist link is `https://packagist.org/packages/kinetis/`, the
  vendor page (was `…/kinetis/framework`).
- `kinetis.css` gains the ABlog rules, so its `?v=` checksum changes on every
  page. Docs pages have no ABlog markup, so they render the same.

## 0.1.1

One main landmark per page. This is a patch release even though it removes an
attribute, because no released consumer depends on it: neither kinetis nor
vector-dev has integrated 0.1.0.

- `role="main"` is removed from `<article class="bd-article">`. This reverses
  the 0.1.0 "restored on the article" entry. pydata's
  `<main id="main-content" role="main">` is now the page's single main
  landmark, and the article stays the `data-pagefind-body`.
- The `kinetis.css` heading selectors use `.bd-article h1`–`h6` instead of
  `article[role="main"]`. They match the same elements.
- `tools/check_url_baseline.py` reads anchors from the page's main landmark,
  which is the outermost `<main>` or `role="main"` element, and skips
  `data-pagefind-ignore` subtrees. Under Furo that landmark is still
  `<article role="main">`, so Furo results are unchanged. Under pydata it also
  covers pages without an article, such as `search.html`. The missing-anchor
  error now reads `missing from the main landmark`.

## 0.1.0

First release. No consumer uses it yet.

- `kinetis_website_theme`, inheriting `pydata-sphinx-theme==0.23.0` on
  `sphinx>=8.0,<9`. Extras `blog` (`ablog>=0.11,<0.12`) and `notfound`
  (`sphinx-notfound-page>=1.0,<2`) are declared for the website.
- Defaults merged into `html_theme_options` where the consumer set none:
  - Navbar: the horizontal logo `logo-h.svg` (the outline K of
    the mark extended to KINETIS, with the comet in front of the I) to `https://kinetis.dev/`, the site nav, search, the theme
    switcher and GitHub (`https://github.com/kinetis-dev`).
  - "On this page" secondary sidebar, no breadcrumbs, no ethical-ads slot,
    prev/next links, `show_toc_level: 2` and `navigation_with_keys: False`.
  - Furo's Pygments pair, `a11y-light` and `native`.
  - `html_sidebars = {"**": ["kinetis-sidebar-nav"]}` when empty.
- Site navigation: Home `/`, Docs `/docs/`, Vector `/vector/docs/`. The
  active item is chosen by longest prefix of the deployed path
  (`html_baseurl` path + page), with `aria-current="page"` and `.active`.
- `<title>` in Furo's format: `Page - Project`, and the project name alone on
  the root document.
- The three root-relative `/assets/favicon.*` links.
- `<meta name="robots" content="noindex">` on `404`, on pages matching
  `kinetis_noindex_patterns`, and on pages with front matter
  `kinetis_noindex: true`.
- `<article role="main">` restored on the article, with `data-pagefind-*`
  attributes on the article, navbar and sidebars.
- Footer: copyright, Docs, GitHub, Packagist.
- `kinetis.css`: the kinetis.dev colour tokens for light and dark, red `h1`,
  amber `h2`–`h6`, and full-width `table.docutils`.
- `kinetis_index_as_directory` and `kinetis_prune_sitemap` are registered but
  have no effect until 0.2.0.
- `tools/check_url_baseline.py` (the kinetis URL guard) with a sample-site
  baseline, and `tools/bump_pin.py` for consumer pin bumps.
