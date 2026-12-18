# Taraksh's Creation — personal portfolio

This repository contains the source for Taraksh's Creation. It is a small, static website designed to be hosted directly with GitHub Pages. There is no build step, package manager, or server-side code; the F1 theme loads Google's `<model-viewer>` component on demand to display the local F1 car model.

## What the site is

The site introduces Taraksh and presents selected projects, an achievement, and a short biography. It uses a responsive dark visual design with Midnight, Garden, Orchid, and F1 themes, CSS-created decoration, and inline SVG icons. F1 is the default when no theme has been saved. Its optional car model uses Google's `<model-viewer>`, loaded only when that theme is selected, with a CSS pit-lane stage and pointer-driven camera. F1 also uses a desktop-only custom cursor; both effects respect reduced-motion preferences. It does not use a personal photograph.

Visitors can switch themes from the header; the selected theme is saved in the current browser. The F1 theme also respects the device's reduced-motion setting.

The portfolio is intended to be readable by people, search engines, assistive technologies, and AI tools that inspect public web pages. Text in the page is the source of truth; decorative graphics are not a substitute for the written descriptions.

## Repository contents

| File | Purpose |
| --- | --- |
| `index.html` | Complete single-page site: markup, responsive styles, external links, metadata, and structured data. |
| `privacy.html` | Privacy policy for the portfolio and Taraksh GPT. |
| `terms.html` | Terms for the portfolio and Taraksh GPT. |
| `legal.css` | Shared responsive styling for the policy pages. |
| `taraksh-creation-mark.png` | Transparent site logo used in the header, Apple touch icon, and web manifest. |
| `favicon.svg` | Racing-red cube favicon used in the browser tab. |
| `formal_1_low_poly.glb` | Local 3D car model displayed in the F1 theme. |
| `robots.txt` | Crawler guidance and sitemap URL for the published site. |
| `sitemap.xml` | XML sitemap for the home page and policy pages. |
| `README.md` | Project overview, hosting and search setup, and maintenance guidance. |

Sections such as Projects, Achievements, and About are all part of `index.html`. Their `#projects`, `#achievements`, and `#about` links are in-page navigation anchors, not separate pages; do not add them as separate sitemap entries.

## Deploy with GitHub Pages

1. Put these files at the root of the GitHub repository that will host the site.
2. Push the files to GitHub.
3. Open the repository’s **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select the branch containing the site, and select the repository root (`/`) as the folder.
5. Save the settings and wait for GitHub Pages to publish the site.
6. Open the Pages URL shown in repository settings and check that the home page, navigation, external links, and mobile layout work.

This static site does not need a GitHub Actions workflow or build command. The F1 theme needs an internet connection to load Google's `<model-viewer>` component when selected; the car model itself is stored in this repository. The other themes do not load that component. If the repository uses a custom domain later, configure it through GitHub Pages and use that same domain consistently in the sitemap, canonical link, and Search Console property.

### Public URL and sitemap

The current public Pages URL is `https://tarakshchoudhary.github.io/About-me-website/`. The sitemap and robots file use this address. If the Pages URL changes, update the canonical links in the HTML pages, sitemap `<loc>` values, and `Sitemap:` address in `robots.txt` together.

After publishing, open the home page, both policy pages, `robots.txt`, and `sitemap.xml` at the public URL to confirm they are reachable and contain no placeholders.

## Privacy policy and Google OAuth verification

The privacy and terms pages are linked from the portfolio footer. The privacy policy describes Taraksh GPT’s Google sign-in data, account and chat storage, AI/search providers, retention, and deletion requests. Keep it accurate if the app’s implementation or providers change.

The chatbot is hosted in a separate repository. To satisfy Google’s app verification checks, add visible links to these policy pages from the chatbot’s own homepage and interface, and set the matching URLs in the OAuth consent screen. The current `github.io` address is useful for public hosting but is not a domain you own for Google’s verified-domain requirement. Use a custom domain you control, verify it in Google Search Console (typically with DNS), configure it for GitHub Pages, and use that same verified domain for the app homepage and policy URL. Publishing policy text alone cannot establish domain ownership or complete Google verification.

## Google Search Console

Google Search Console account access and ownership verification must be completed by the site owner. This repository does not contain a verification token because no token has been provided.

1. Publish the site and confirm its public URL.
2. Open [Google Search Console](https://search.google.com/search-console/) and add a **URL-prefix** property for the exact published URL. For a project site, include the repository path.
3. Choose the **HTML tag** verification method. Copy the full `<meta name="google-site-verification" ...>` tag supplied by Google and place it in the `<head>` of `index.html`. Preserve the token exactly.
4. Commit and push the change, wait for GitHub Pages to redeploy, then select **Verify** in Search Console.
5. After verification, submit the full public URL to `sitemap.xml` in the Search Console **Sitemaps** report. The URL must match the `Sitemap:` address in `robots.txt`.
6. Use **URL Inspection** to request indexing of the home page if appropriate. Review indexing and crawl reports over time; inclusion and ranking are controlled by Google and are not guaranteed by this repository.

If Google provides an HTML verification file instead of a meta tag, place that exact file at the repository root and keep its filename and contents unchanged. Never commit passwords, account recovery codes, or other credentials.

## Search and crawler files

### `robots.txt`

`robots.txt` is a public set of crawl preferences, not access control. The current policy allows general crawlers to access the public site and points to its sitemap. Do not use this file to hide private data; anything deployed to a public GitHub Pages site can be viewed directly.

### `sitemap.xml`

The sitemap lists the home page and the privacy and terms pages. A sitemap helps crawlers discover a URL but does not force crawling, indexing, or a particular search result. Keep each `<loc>` absolute and publicly reachable. Update `<lastmod>` only when a page receives a meaningful content update.

### Metadata and structured data

`index.html` provides a page title, description, author, canonical URL, crawler directive, Open Graph and X/Twitter summary metadata, and JSON-LD `Person` structured data. There is no social sharing image because the site intentionally has no personal photo or supplied preview image.

Structured data should describe information that is also visible and accurate on the page. Keep social profile URLs in JSON-LD aligned with the actual profile links. Do not add a location, contact information, age, or other personal details unless Taraksh explicitly asks for them.

## Content and links

- **Projects:** Slide Flow, Word Flow, Excel Flow, and Taraksh’s Chatbot. Their descriptions and outbound project URLs are maintained in `index.html`.
- **Achievement:** first place in Foot Print — App Designing at the ATHENA Interschool Competition. The Instagram post is the source link; keep its linked description factual.
- **About:** a short introduction and a link on the school name to the school website.
- **Social links:** GitHub, X, Instagram, and LinkedIn links, plus the Discord server invite in the home-page hero.

Check any public claim, project destination, and profile link before changing it.

## Notes for AI coding assistants

When modifying this repository:

1. Read the relevant section of `index.html` before editing. The page is self-contained; prefer a small change in the existing file over adding a framework or build system.
2. Preserve responsive layouts, keyboard-visible focus styles, the skip link, semantic headings, descriptive link text, and accessible names for decorative SVGs. Mark purely decorative graphics `aria-hidden="true"`.
3. Keep the dark theme and existing CSS naming patterns. Test the smallest affected viewport as well as a desktop viewport after layout changes.
4. Keep external links using `rel="noopener noreferrer"` when they open a new tab.
5. Do not invent biography details, achievements, links, or school information. Ask Taraksh when a fact or destination is uncertain.
6. Do not add a photograph or third-party analytics/tracking without explicit approval.
7. When changing public-page URLs, update the canonical URL, `og:url`, `robots.txt`, `sitemap.xml`, and this README consistently.
8. Treat Google verification tokens as secrets for configuration purposes: add only the exact public verification tag/file Google requires, never account credentials.
9. Keep the sitemap limited to public canonical pages. Do not add fragment URLs for sections of this one-page site.

## Local preview and checks

Open `index.html` in a browser for a local preview. Before publishing, check:

- The home page loads without horizontal overflow at narrow and wide viewport widths.
- Navigation anchors reach their sections.
- External links use the intended destinations.
- The school-name link opens the school website.
- `robots.txt` and `sitemap.xml` point to the deployed site and each public page.
- The deployed canonical URL, sitemap `<loc>`, `robots.txt` sitemap address, and Search Console property all refer to the same site.

