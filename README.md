# Astro Minimal Template

A minimal Astro starter with strictest TypeScript, shared page metadata and
replaceable neutral assets. Start with `src/pages/index.astro` and add pages as
your project grows. The default page uses browser-native styling and fonts,
with no application JavaScript, author CSS or downloaded webfont.

## Requirements

- Node.js 24.8.0 or newer
- Bun 1.5.0, pinned in `package.json`

## Setup

Create a project from this template with the Astro CLI:

```sh
bun create astro@latest --template cevdetch/astro-minimal-template
```

Or create a repository with [Use this template](https://github.com/cevdetch/astro-minimal-template/generate),
then clone your copy.

Run these commands from the project root:

```sh
bun install --frozen-lockfile
bun run dev --background
```

Open the local URL from the server output. Use `bun run dev status`,
`bun run dev logs`, and `bun run dev stop` to manage the background server.

## Make it yours

1. Set your production `site` in `astro.config.mjs`, or pass it with `--site`
   when building. See [Production URL](#production-url).
2. Replace the site name, author and repository in `src/config.ts`. See
   [Site identity](#site-identity).
3. Rewrite `src/pages/index.astro` and add your own routes in `src/pages/`, each
   with a title and description. See [Page metadata](#page-metadata).
4. Replace the icons in `public/`. See [Starter assets](#starter-assets).
5. Delete `src/pages/docs/` and the documentation section of
   `src/pages/index.astro` when you no longer need the guides. They describe
   the starter, not your project; the sitemap drops them on the next build.
   The tests in `tests/demo/` cover only this demo content and skip themselves
   once it is gone; delete them with the guides.
6. Run `bun run verify` with your `site` configured, then deploy.

The guides in `src/pages/docs/` are published at
[astro-minimal-template.pages.dev/docs/](https://astro-minimal-template.pages.dev/docs/).
They cover the metadata defaults, the build checks, deploying to Cloudflare
Pages and these steps in more detail.

## SEO checklist

What the starter does for search engines on every build:

- Writes an absolute, self-referencing canonical URL for each page, in the
  trailing-slash form the host serves.
- Ends inner page titles with the site name (`Page - Site`) and starts the
  homepage title with it (`Site: what it does`).
- Adds Open Graph tags, a 1200×630 title card and
  `twitter:card="summary_large_image"` to each eligible page.
- Adds `WebSite` structured data to the homepage, with the author as publisher,
  and `SoftwareSourceCode` data to a page that opts in with `sourceCode`.
- Generates a sitemap index that lists only indexable pages, and a robots.txt
  that allows crawling and names the sitemap.
- Serves a `noindex` 404 page, and can mark single pages or a whole preview
  build `noindex`.
- Fails the build or the output checks when a page's metadata is missing or
  inconsistent, and audits the HTML with deadhead.

What you still have to do:

- Set the production `site`; the build fails without it.
- Write a distinct title and a one- or two-sentence description for every
  page, and give the homepage a `home` title that says what the site does.
- Set `name`, `author`, `repository` and `license` in `src/config.ts`, or
  delete the lines you do not want. The starter ships a placeholder author.
- Remove `sourceCode` from the homepage's layout unless the homepage presents
  your repository's code.
- Check the generated title cards, or supply a manual `image` where a picture
  says more.
- After the first deployment, add the site to Google Search Console and Bing
  Webmaster Tools and submit `sitemap-index.xml` in both.

## Commands

| Command | Purpose |
| --- | --- |
| `bun run check` | Check Astro and TypeScript files for errors |
| `bun run lint:unused` | Find unused files, exports and dependencies with knip |
| `bun run test` | Test metadata, URL resolution and title-card generation |
| `bun run test:build` | Check configuration and rendered metadata with real builds |
| `bun run build` | Build the static site into `dist/` |
| `bun run verify:output` | Validate the last recorded successful build output |
| `bun run lint:html` | Audit the recorded output directory with deadhead |
| `bun run verify` | Run type checks, the unused-code check, both test suites, a fresh build, output checks and HTML audit |
| `bun run preview` | Preview the production build |
| `bun run astro --help` | Read Astro CLI help |

Use `bun run preview status`, `bun run preview logs` and `bun run preview stop` to manage
the preview server.

With `site` configured, run `bun run verify` before committing changes. Astro's
build command alone does not run the type checker or tests.

## Production URL

Uncomment `site` in `astro.config.mjs` and replace `https://example.com` with your
production origin before building, or supply it with `--site`. The starter keeps
this value unset so copied projects do not inherit another site's canonical URLs.
Preserve the existing imports and integration order:

```js
export default defineConfig({
  site: 'https://example.com',
  trailingSlash: 'always',
  integrations: [
    siteValidation(),
    indexing.collect,
    socialImages(),
    sitemap({ filter: indexing.filter, customPages: indexing.sitemapPages }),
    indexing.finalize,
  ],
});
```

`https://example.com` is a documentation example; replace it with your domain.
A build fails if `site` is missing or includes credentials, a path, a query, or
a fragment. HTTP and HTTPS origins
may include a port and a root slash. Development works without `site`.

`trailingSlash: 'always'` makes every page URL end in a slash, such as
`/about/`. That matches Astro's default directory output, where `about.astro`
becomes `about/index.html`: static hosts such as Cloudflare Pages serve that file
at `/about/` and redirect `/about` there. Canonical links, Open Graph URLs, the
sitemap all use the slash form, so link to pages
with it too. The development server answers `/about` with a 404 that names the
expected form, so a link without the slash shows up before deployment. If you
change the setting after launch, redirect the old URLs to the new form.

For a subpath deployment, set `base: '/project/'` alongside the origin. Leave
`base` out for a site at the domain root. See Astro's
[site and base configuration](https://docs.astro.build/en/reference/configuration-reference/#site).

You can override the origin for one build without editing configuration:

```sh
bun run build --site https://example.com
```

The typed helpers in `src/lib/seo.ts` resolve relative metadata URLs against the
project root, including `base`. A leading `/` uses the domain root; an absolute
URL keeps its own origin. Explicit queries remain intact. Canonical URLs reject
fragments; page URLs discard request queries and fragments. The helpers validate
URL syntax without fetching the target.

### Cloudflare Pages

For this static starter, connect your repository through the
[Cloudflare Pages dashboard](https://developers.cloudflare.com/pages/framework-guides/deploy-an-astro-site/#deploy-via-the-cloudflare-dashboard).
Use these build settings, replacing the example origin:

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Build command | `bun run build --site https://example.com && bun run verify:output && bun run lint:html` |
| Build output directory | `dist` |
| `NODE_VERSION` | `24.8.0` |
| `BUN_VERSION` | `1.5.0`, matching `packageManager` |

Cloudflare documents these toolchain overrides in its
[build image settings](https://developers.cloudflare.com/pages/configuration/build-image/#override-default-versions).
If you set the real `site` in `astro.config.mjs`, the build command can start with
`bun run build` instead. Keep the production origin for preview builds too; set
`SITE_NOINDEX=true` in Cloudflare's preview environment to add noindex metadata.
Leave it unset for production. Add your domain in the project's custom-domain
settings; the `site` value controls generated URLs and does not configure DNS.

## Site identity

`src/config.ts` holds the values that identify your site. Replace them before
you deploy:

```ts
export const siteConfig: SiteConfig = {
  name: 'Your project',
  author: { name: 'Your name', url: 'https://example.com/' },
  repository: 'https://example.com/your-project',
  license: 'MIT',
  socialImages: true,
};
```

`name` goes into every page title, as described under [Titles](#titles). Every
Layout page ends with a plain footer: "By" and a link to `author.url`, then a link to
`repository`. The homepage also carries
[`WebSite` structured data](https://developers.google.com/search/docs/appearance/site-names)
with the site name, its URL, the page language and the author as publisher, in
one `@graph`:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "WebSite",
      "@id": "https://your-project.example.com/#website",
      "url": "https://your-project.example.com/",
      "name": "Your project",
      "inLanguage": "en",
      "publisher": {
        "@type": "Person",
        "@id": "https://example.com/#person",
        "name": "Your name",
        "url": "https://example.com/"
      }
    }
  ]
}
```

The publisher's `@id` is `author.url` with `#person` appended. If your own site
describes you as a `Person` with that `@id`, the sites you publish all point to
one description of you. Each node repeats the name and URL, because search
engines read one page at a time. Both URLs must be absolute HTTP(S) URLs;
invalid values fail the build.

The starter ships a placeholder author, `Your Name` at `https://example.com/`.
Replace it with your own name and site before you deploy.

Delete the `author` line to drop the credit and the publisher, or the
`repository` line to drop the source link. With neither, the layout renders no
footer. The structured data itself needs only `name` and `site`.

### Source code data

The starter's own homepage is about its code, so it passes `sourceCode` to the
layout. That adds a `SoftwareSourceCode` node to the page's graph, with
`repository` as `codeRepository`, TypeScript and Astro as languages, `license`
as an SPDX URL and the author:

```json
{
  "@type": "SoftwareSourceCode",
  "@id": "https://your-project.example.com/#code",
  "url": "https://your-project.example.com/",
  "mainEntityOfPage": "https://your-project.example.com/",
  "name": "Your project",
  "codeRepository": "https://example.com/your-project",
  "programmingLanguage": ["TypeScript", "Astro"],
  "license": "https://spdx.org/licenses/MIT.html",
  "author": { "@type": "Person", "@id": "https://example.com/#person", "name": "Your name", "url": "https://example.com/" }
}
```

A copy of the starter is usually a site, not a template, and its homepage
describes the site's content rather than its source. Remove `sourceCode` from
`src/pages/index.astro` in that case; keeping `repository` for the footer link
does not add the node. Keep it if your homepage does present your code, such as
a library's or another template's. Without `repository`, `sourceCode` adds
nothing. `license` takes one SPDX identifier, such as `MIT`; delete it to leave
the licence out.

No page carries a generic `WebPage` node, and the guides in `src/pages/docs/`
carry no article data because they have no publication dates.

## Page metadata

Use `src/layouts/Layout.astro` for each full page. Supply a nonblank `title` and
`description`; the layout preserves their complete text, adds the site name to
the title and escapes both as HTML. For example, in `src/pages/about.astro`:

```astro
---
import Layout from '../layouts/Layout.astro';
---

<Layout title="About" description="Learn about this project.">
  <main>
    <h1>About</h1>
    <p>Write your page content here.</p>
  </main>
</Layout>
```

| Prop | Type | Behavior |
| --- | --- | --- |
| `title` | `string`, required | Page title; with the site name added, the HTML title and, when an image exists, Open Graph title |
| `description` | `string`, required | HTML description and, when an image exists, Open Graph description |
| `home` | `boolean` | Defaults to `false`; `true` puts the site name first and adds `WebSite` structured data, for the homepage |
| `sourceCode` | `boolean` | Defaults to `false`; `true` adds `SoftwareSourceCode` data for `repository`, for a page that presents the code |
| `lang` | `string` | Defaults to `en`; supply a nonblank language tag |
| `dir` | `'ltr' \| 'rtl' \| 'auto'` | Omitted by default; set direction when needed |
| `canonical` | `string \| false` | Defaults to the production page URL; override it or pass `false` to omit the link |
| `noindex` | `boolean` | Defaults to `false`; `true` adds `<meta name="robots" content="noindex">` |
| `image` | `{ src?: string; alt?: string } \| false` | Omit `src` for an automatic title card; supply `src` for a manual image, or use `false` for no social block |

### Titles

The layout adds the `name` from `src/config.ts` after each page title with a
hyphen, so `title="About"` becomes `About - Your project`. On the homepage, pass `home` and describe what
the site does in `title`; the site name then comes first:

```astro
<Layout home title="a short line on what it does" description="What your project offers.">
```

That renders `Your project: a short line on what it does`. Search results cut
long titles short, so put the words that tell your pages apart first. The site
name also fills `og:site_name` on pages with a social image, and automatic title
cards show the complete title.

Language and direction are separate. For a right-to-left page, use a suitable
language tag and set `dir="rtl"`. Use a manual image or disable the social block
because the bundled card renderer does not support RTL text:

```astro
<Layout title="حول المشروع" description="معلومات عن المشروع." lang="ar" dir="rtl" image={false}>
  <main><h1>حول المشروع</h1><p>معلومات عن المشروع.</p></main>
</Layout>
```

Override `canonical` when another URL represents the same content, such as a
print view pointing to its main article. `noindex` preserves the canonical link
and any manual image. Use `canonical={false}` or `image={false}` to omit them.
For a print view that should stay out of search results:

```astro
<Layout
  title="Print: Project guide"
  description="A printable project guide."
  canonical="guide/"
  noindex={true}
  image={false}
>
  <main><h1>Project guide</h1><p>Your printable content.</p></main>
</Layout>
```

`canonical="guide/"` resolves under the configured project root. Use
`noindex={false}` for the ordinary default. These props do not change a page's
HTTP status.

### Manual social images

Add your image to `public/`, or use an absolute image URL. Pass its path in
`image.src`:

```astro
<Layout
  title="About"
  description="Learn about this project."
  image={{ src: 'images/about.png', alt: 'The project team at work.' }}
>
  <main>
    <h1>About</h1>
    <p>Write your page content here.</p>
  </main>
</Layout>
```

With an image, the layout adds Open Graph type, URL, title, description, site name
and image, plus `twitter:card="summary_large_image"` after the image tags. `og:url` follows the canonical override;
with `canonical={false}`, it uses the production page URL.

`image.alt` is optional. Supply it when you want an image description; missing
or blank alt adds no `og:image:alt`. The layout does not invent alt from the title
or description. An alt-only object supplies alt for an eligible automatic card;
it does not make an otherwise excluded page eligible.
Manual image URLs receive syntax validation without a download or dimension check.

When neither a manual nor an automatic image applies, the page keeps its HTML
title and description and emits no Open Graph or Twitter tags. Preview cards
then depend on the sharing service's fallback behavior. In development without
`site`, the layout omits canonical and social metadata, including absolute manual
images.

## Automatic title cards

Static pages using Layout get a local 1200×630 PNG during the production build
when you omit `image.src`. The card shows the title in Noto Sans on a neutral
background. Long titles wrap to five lines and end with an ellipsis; HTML and
Open Graph metadata retain the full title and description. `image.alt` stays
optional; the layout emits `og:image:alt` only for nonblank supplied text.

Use `image={false}` to disable a page's social block. A manual `image.src` bypasses
generation. Page-level `noindex={true}`, the supplied 404, redirects and pages
that bypass Layout do not generate cards. Development and on-demand pages do not
generate them either; manual social metadata still works when `site` is set.
Preview-wide `SITE_NOINDEX=true` keeps otherwise eligible automatic cards.

To disable automatic cards project-wide, set `socialImages: false` in
`src/config.ts`. Manual images, page metadata and crawlers keep working. The
build loads the renderer and font only when an eligible page needs a card.
Generation adds build work, build dependencies and a bundled font; visitors
receive PNGs without application JavaScript, CSS or a webfont. A generation
failure stops the build. Deploy output from successful builds.

Edit `src/lib/social-card.ts` to change the artwork. The bundled static Noto Sans
Regular 400 comes from the official NotoSans-v2.015 release. Its original
[SIL Open Font License](src/assets/social-fonts/OFL.txt) and provenance sit beside
the font in `src/assets/social-fonts/`. Keep the relevant license when replacing
it. Latin, Greek and Cyrillic samples are covered; the font does not cover all
Unicode. Unsupported glyphs fail with the page URL; use a tested font, a manual
image or `image={false}`. Automatic RTL card shaping is unverified and fails
generation. Use a manual image or `image={false}` for RTL pages; ordinary RTL
HTML remains available.

The registered integration reserves `base/_social/`, including when generation
is disabled. Keep consumer assets, routes and same-origin manual image URLs out
of that namespace. A collision fails the build and preserves consumer files.
Generated names hash the request pathname, so canonical aliases keep distinct
images. A title change keeps the image URL: configure host revalidation and
refresh sharing-service caches when needed. Avoid immutable caching for these
route-stable files. Full rebuilds remove old cards after route deletion,
disablement or a switch to a manual image.

### Remove automatic generation

1. Set `socialImages: false` in `src/config.ts` and keep that lightweight setting.
2. Remove the `socialImages` import and integration call from `astro.config.mjs`.
3. Delete `src/integrations/social-images.ts`, `src/lib/social-card.ts`,
   `src/lib/social-renderer.ts` and `src/assets/social-fonts/`.
4. Remove `tests/unit/social-images.test.ts` and `tests/build/social-images.test.ts`,
   which test the feature you removed.
5. Run `bun remove satori`. Keep `parse5` for indexing and Sharp for the
   output checks, which also use it to decode generated PNGs.
6. Run `bun run verify` with your `site` configured. Manual images, sitemap and
   robots remain available. Removing the integration releases its reserved
   namespace.

## Preview noindex

Set `SITE_NOINDEX=true` when building a preview that search engines should not index:

```sh
SITE_NOINDEX=true bun run build --site https://example.com
```

An unset value defaults to false. When set, use the exact string `true` or `false`;
empty values, whitespace, numeric values and other spellings fail validation.
Page props accept booleans: use `noindex={true}` or `noindex={false}`. A page cannot
override preview-wide noindex. Production canonical and manual-image URLs stay
the same. Eligible automatic cards remain enabled. A robots meta tag asks
crawlers not to index a page; it does not restrict access to its content.

## Sitemap and robots

The starter uses [Astro's official sitemap integration](https://docs.astro.build/en/guides/integrations-guide/sitemap/).
Keep the integration order in `astro.config.mjs`: collect page policy, generate
automatic cards, generate the official sitemap, then verify crawler output.
The collected `sitemapPages` array supplies actual emitted URLs through
`customPages`, including `.html` URLs in file output mode. You do not maintain a
separate route list.

The sitemap includes ordinary indexable pages. It excludes page-level noindex,
404/500 pages, redirects, and pages whose canonical points to a different URL.
`canonical={false}` alone keeps a page eligible. Preview-wide `SITE_NOINDEX=true`
preserves the production sitemap selection.

Pages that bypass Layout use their own robots and canonical metadata for this
selection. Copied `public/` HTML does not enter page discovery. The build preserves
request-path encoding for metadata; Astro still normalizes paths when matching
routes, so avoid routes that differ only by repeated percent encoding.

`src/pages/robots.txt.ts` generates crawler rules from `site` and `base`. It allows
crawling so crawlers can read noindex metadata, and advertises the absolute
`sitemap-index.xml` URL. The index points to the integration's standard sitemap
chunks. If no pages qualify, the integration creates no XML and the finalizer
omits the `Sitemap:` line. Development without `site` also omits that line.

For subpath hosting, crawlers need rules at the domain root: `/robots.txt`.
Ask the host owner to publish or merge the generated rules there and preserve the
absolute sitemap URL. A file served only at `/project/robots.txt` is insufficient.

A build fails on ambiguous page output, malformed internal page markers, missing
sitemap chunks, stale sitemap XML or inconsistent crawler references. Successful
output contains no internal markers. The ignored `.astro/starter-build.json`
records the actual origin, base, output directory and emitted pages for local checks;
deploy only the contents of your configured output directory.

## Not-found page

`src/pages/404.astro` provides a semantic not-found page with a base-aware home
link. It sets `noindex={true}`, `canonical={false}` and `image={false}`.
Configure your static host to serve `404.html` with an HTTP 404 status for missing
URLs. The page metadata does not configure the host's response status.

## Project files

Add routes in `src/pages/`, place static assets in `public/`, and configure Astro
in `astro.config.mjs`. TypeScript uses `astro/tsconfigs/strictest`.

Add project styles and scripts with Astro's ordinary
[CSS](https://docs.astro.build/en/guides/styling/) and
[client-side script](https://docs.astro.build/en/guides/client-side-scripts/)
support; the output checks allow both. See the
[Astro documentation](https://docs.astro.build) for routing, components and
configuration.

Astro adds the CSS that components import, and their `<style>` blocks, at the
end of `<head>`, after the page metadata. To load a site-wide stylesheet
earlier, in the order [capo.js](https://rviscomi.github.io/capo.js/)
recommends, import its URL in `src/layouts/Layout.astro` and link it right
after the title. Astro still bundles, minifies and hashes the file:

```astro
---
import stylesheet from '../styles/site.css?url';
---
<title>{seo.title}</title>
<link rel="stylesheet" href={stylesheet} />
```

## Starter assets

The starter includes a replaceable neutral C mark. The page declares only
`public/favicon.ico`, which contains one 48×48 PNG image. Replace this file to
change the browser icon.

The asset set also includes `logo.svg` with reduced-motion-aware animation, a
static `icon.svg`, `apple-touch-icon.png` at 180×180, and opaque, padded
`icon-192.png` and `icon-512.png`. These extra assets have no declarations in the
starter page; use them when adding your project's logo or installation metadata.

To replace the set, use [favseed](https://github.com/cevdetch/favseed), a
browser-based favicon generator. Generate the files from your own SVG and copy them into `public/`,
replacing the existing files with the same names:

```text
logo.svg
icon.svg
favicon.ico
apple-touch-icon.png
icon-192.png
icon-512.png
```

The filenames match favseed's output. Keep the existing ICO declaration for the
default page; add Apple and manifest links only if your project needs them, using
the optional installation recipe below. Generating the assets requires no
favseed dependency or integration in this starter.

The checked-in assets need no image-generation package or external checkout to
build. After replacing an icon, check browser and host caches. These unversioned
asset URLs need revalidation; avoid immutable caching for them.

## Verification and updates

`bun run verify` runs `check`, `lint:unused`, `test`, `test:build`, `build`, `verify:output` and
`lint:html` in order, stopping on a failure. Configure `site` before running it.

The build tests exercise package removal too. That step may need registry access
even after a frozen install, because Bun resolves dependency metadata.

For a one-off build origin or output override, run the build and output checks
as separate commands, alongside the type and test checks:

```sh
bun run build --site https://example.com --base /project/ --outDir ./site-output/
bun run verify:output
bun run lint:html
```

The build records its actual origin, base, output directory and emitted pages in
`.astro/starter-build.json`. Both output commands read that receipt, so CLI
changes to `site`, `base` or `outDir` carry through without editing a script.
A missing or invalid receipt asks you to build first. These standalone commands
inspect the recorded output; they do not rebuild after source changes. Use
`bun run verify` to validate a fresh build of your current source.

The output verifier checks Layout pages for complete required metadata,
canonical/social consistency and leaked internal markers. It decodes generated
PNGs and checks their route identity and dimensions, without downloading or
probing manual images. It also checks sitemap chunks and robots references
against the recorded selection. Pages that bypass Layout keep their own
metadata policy. Consumer CSS, JavaScript and fonts are allowed.

[deadhead](https://www.npmjs.com/package/deadhead) audits HTML across the recorded
output directory, including copied public HTML. The wrapper uses the published
CLI's default rules and failure threshold, preserves its nonzero exit status,
and leaves files unchanged. It supplies no fixes, rule overrides or baseline.

[CI](.github/workflows/ci.yml) runs these checks on Node 24.8.0, the oldest
supported version, using frozen Bun installs and pinned Actions. Its build uses an explicit
`https://example.test` origin; the template's `site` remains yours to configure.
The workflow has read-only repository permissions and performs verification.

Update direct dependencies in reviewable changes and keep `packageManager` and
`bun.lock` consistent. Run `bun run verify` after upgrades. Review pinned
Action updates and keep the Node engine requirement and the CI Node version aligned.
For renderer or font changes, inspect short, long and multilingual cards;
recheck glyph coverage, PNG dimensions, output size and build cost. Preserve the
font's applicable license and update its provenance when replacing it.

## Optional installation metadata

To add a project name and icons for browsers that support installation, create
`src/pages/manifest.webmanifest.ts` in your project. Replace the example names:

```ts
import type { APIRoute } from 'astro';

export const GET: APIRoute = () => {
  const base = `${import.meta.env.BASE_URL.replace(/\/$/, '')}/`;
  const manifest = {
    name: 'Your project',
    short_name: 'Project',
    id: base,
    start_url: base,
    scope: base,
    display: 'standalone',
    icons: [
      { src: `${base}icon-192.png`, sizes: '192x192', type: 'image/png' },
      { src: `${base}icon-512.png`, sizes: '512x512', type: 'image/png' },
    ],
  };

  return new Response(JSON.stringify(manifest), {
    headers: { 'Content-Type': 'application/manifest+json' },
  });
};
```

Astro [builds this endpoint into a static file](https://docs.astro.build/en/guides/endpoints/#static-file-endpoints).
`BASE_URL` keeps the start URL, scope and icon paths under `/` or your configured
subpath, such as `/project/`. Normalizing the final slash also handles
`trailingSlash: 'never'`. The `id` identifies the installed app; keep it stable
after deployment, even if you later change `start_url`. Use your own branding;
the supplied PNGs are 192×192 and 512×512 general-purpose icons.

Add this link beside the favicon in `src/layouts/Layout.astro`:

```astro
<link
  rel="manifest"
  href={`${import.meta.env.BASE_URL.replace(/\/$/, '')}/manifest.webmanifest`}
/>
```

For an Apple Home Screen icon, add the existing 180×180 PNG:

```astro
<link
  rel="apple-touch-icon"
  sizes="180x180"
  href={`${import.meta.env.BASE_URL.replace(/\/$/, '')}/apple-touch-icon.png`}
/>
```

If your project needs branded browser or launch-screen colors, choose its own
`theme_color` and `background_color` manifest values and an optional
`theme-color` meta tag in Layout. Keep those colors consistent with your UI.

Build and preview with your configured `site` and `base`. Check that the manifest
link and icons resolve, the start URL stays within scope, and your host serves
`.webmanifest` as `application/manifest+json`. Production installation requires
HTTPS; localhost and loopback addresses support local checks. Installation UI and
support vary by browser and platform; see the
[manifest installation requirements](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable).
Offline behavior requires a separate implementation; this recipe adds metadata.

## License

[MIT](LICENSE). Replace the starter assets with your own branding when needed.
