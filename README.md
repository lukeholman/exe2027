# Evolution × Ecology 2027 — maintainer guide

A standalone Hugo site with no external theme, JavaScript, Node or web font dependencies. All 2027 facts are intentionally unconfirmed; the 2026 meeting is a structural reference, not a source of 2027 commitments.

## 1. Start locally

Install Hugo using https://gohugo.io/installation/ (standard edition is sufficient). On macOS with Homebrew: `brew install hugo`; on Windows with winget: `winget install Hugo.Hugo.Extended`; on Linux use a current official release if the distribution package is old. Verify `hugo version`. Open `exe2027.Rproj` in RStudio, or open the folder in your editor. In its Terminal (not R console), run:

```sh
hugo server --disableFastRender
```

Open the URL printed by Hugo (usually http://localhost:1313/). Edit `content/_index.md` and save. Refresh is automatic. Stop with Ctrl+C. If the terminal cannot find Hugo, restart RStudio after installing and check PATH.

## 2. Edit content

`hugo.toml` is the central configuration. Set dates, location, status, approved contact address, host and registration URL. Leave unknown values empty or explicitly unconfirmed. `content/` contains Markdown pages. YAML front matter is between `---` delimiters. `weight` controls navigation order, `nav` controls the link label (empty hides it), `featured` controls homepage cards. Keep titles quoted when they contain punctuation. Use Markdown headings starting at `##` because the template supplies the page's H1.

Add internal links using Hugo's `relref` shortcode, e.g. `[Programme]({{< relref "/programme" >}})`. Use ordinary Markdown for external links. For photos, place files under `static/images/`; use a relative link via a page bundle or a Hugo `relref` for pages, and for shared static images use the provided `asset` shortcode: `{{< asset "images/your-photo.jpg" "Meaningful alt text" >}}`. No raw HTML is needed.

## 3. People, programme, sponsors

Copy the structure from `examples/speakers.yaml` into `data/speakers.yaml`, replacing fictional values. Keep the indentation and use one list item per speaker. Photo paths omit `static/`. Use JPEG/WebP photos with permission; names and affiliations are displayed adjacent to the decorative portraits. The template displays all supplied people in order. Likewise use `examples/sponsors.yaml` and `examples/programme.yaml` as patterns. Empty lists display a pending message. Never publish the example data as fact.

For a CSV-based programme, use `examples/programme.csv` as a schema (day,time,session,room). Sort rows in R as desired, use one row per parallel session, then run `Rscript scripts/programme_from_csv.R your-programme.csv` from the project root after installing `yaml`. This overwrites `data/programme.yaml`. The website timetable uses a simple accessible list of rows rather than a complex parallel grid.

## 4. Adjust design without CSS

Four hex colours in `hugo.toml` control key accents, ink, paper and highlights. Pale green backgrounds and SVG artwork are fixed defaults in the supplied stylesheet/artwork. Check text contrast after changing colours. Replace `static/images/hero.svg` with your own approved SVG (same name), or ask a web maintainer to change the template for a JPEG. All layout HTML lives in `layouts/`; CSS lives in `static/css/site.css`. You need not touch these for ordinary content edits.

## 5. Publish

Ask the host whether it accepts standalone static HTML at a subdirectory or requires a CMS (WordPress/Drupal). If standalone hosting is allowed, set `baseURL` in `hugo.toml` to the exact public URL including trailing slash, for example `https://society.example.org/conferences/exe2027/`. Run `hugo --minify --cleanDestinationDir` from the root. Give IT the **contents** of `public/` to deploy to that URL, or use the host's approved Git deployment process. Do not send credentials or upload to an unapproved server. If the host only accepts CMS pages, the HTML cannot simply be installed as a theme; reuse the Markdown/data and coordinate with its web team.

The public site contains no booking or payment backend; link to the approved registration platform. No analytics or cookies are intentionally added. The host may add its own technology and policies. Obtain institutional approval for privacy, accessibility, branding, photographs, and code of conduct. Confirm the host's official accessibility statement and privacy links. Test keyboard navigation, mobile layout, headings, contrast, all links, registration and the deployed subdirectory. This starter is not a certified accessibility audit.

Keep the source folder in a private/shared Git repository or institutional storage; do not edit generated HTML in `public/`. Rebuild whenever content changes. Do not put delegate lists, unpublished abstracts, credentials or personal data in the public source.

## 6. Validation status

The source was assembled in an environment without Hugo or R and without package-download network access. A real Hugo build and R execution could not be performed there. Run `hugo version`, `hugo --minify`, and preview locally before publishing. The project uses conventional Hugo base, single and home templates and shortcodes; report any build error with the full terminal message and Hugo version.

## Reference

2026 conference: https://sites.exeter.ac.uk/exe/ . Original artwork is a simple schematic SVG created for this starter, not copied conference branding. Hugo usage: https://gohugo.io/getting-started/usage/ .
