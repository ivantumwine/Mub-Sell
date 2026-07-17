# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Mubs Sell is a static HTML/CSS website for a student marketplace at Makerere University Business School (MUBS), Kampala. Students use it to buy and sell products on campus. Prices are shown in UGX.

There is no build system, package manager, JavaScript framework, test suite, or linter. The site is plain HTML and CSS, edited directly.

## Running the Site

Open the HTML files directly in a browser, or serve the repo root locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

There are no build, test, or lint commands.

## Structure

- `index.html` — home page: logo/search header, `.list` nav, hero (`.sample`), category carousel, popular products, trending phones, footer
- `about.html` — about page
- `contacts.html` — contact form and social links (note the plural filename)
- `style.css` — the single shared stylesheet for all pages
- `bootstrap/` — vendored Bootstrap 5.0.2 (CSS and JS). Pages link `bootstrap/css/bootstrap.css`; the JS bundle exists but is not loaded by any page
- `images/` — assets organized by category subdirectory (`electronics/`, `phones/`, `gaming/`, `clothing/`, `bedings/`, etc.). Many filenames contain spaces and mixed case — match them exactly in `src` attributes

## Key Conventions and Gotchas

- **One stylesheet, ordered by page.** `style.css` is organized in commented sections: index-page styles first, then a `@media (max-width: 700px)` mobile block, then about-page styles, then contact-page styles. Because everything shares one file, later rules override earlier ones — e.g. there are two `footer` blocks, and the contact-section one (near the end of the file) wins on every page. Check for an existing selector before adding a new one, and add new rules in the section for the page they belong to.
- **Two header patterns.** `index.html` uses a white header (logo + search form) plus a `.list` nav section; `about.html` and `contacts.html` use the blue `.header-contact` nav instead. Keep new pages consistent with one of these.
- **Duplicated footer markup.** There is no templating — the footer block is copy-pasted into each page. A change to the footer must be made in all three HTML files.
- **Responsive breakpoint is 700px.** All mobile styles live in `@media (max-width: 700px)` blocks; use the same breakpoint for new responsive rules.
- **Known dangling references** (pre-existing, be aware before "fixing" links): footers link to `contact.html` but the real file is `contacts.html`; category and product links point to `products.html`, which does not exist yet; the carousel prev/next buttons in `index.html` have no JavaScript wired to them (the `.categories` row relies on native `overflow-x: auto` scrolling).
- **Styling stack.** Bootstrap is used lightly (buttons like `btn btn-success`, grid column classes on product cards); most layout is hand-written flexbox in `style.css`. The site font is Poppins, loaded from Google Fonts.
