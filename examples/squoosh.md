# Squoosh SEO page opportunities

- **Input site** [squoosh.app](https://squoosh.app/)
- **Market and date** US English, 2026-11-27
- **Goal** Help more searchers complete an image task, using tools the site can already deliver.

This independent example uses public pages, a dated Google results sample, Ahrefs free volume bands, and a conversion test on the live site. Search Console and conversion data were unavailable. The page decisions are proposals.

## Site inventory

Squoosh's homepage opens a browser-based image editor. It already lets users open an image, compare output settings, and download the result. A visit to `/editor` redirected to the homepage. The sampled paths `/webp-to-png/` and `/sitemap.xml` showed a page-not-found screen on the review date. [Live site](https://squoosh.app/) · [Project source](https://github.com/GoogleChromeLabs/squoosh)

## Page decisions

| Search group | Action | Page | Evidence |
|---|---|---|---|
| `online image compressor`, `compress image online` | Improve the existing page | `/` | The broad query calls for an interactive compressor. In the Google sample for `online image compressor`, Squoosh's homepage was the fifth visible organic result. Make the opening copy describe the compression task and keep the upload action prominent. |
| `webp to png converter`, `convert webp to png online`, `webp to png no upload` | Pilot one focused page | `/webp-to-png/` | This query calls for a fixed PNG output. Ahrefs showed `>1,000` estimated US monthly searches for the exact phrase `webp to png converter` and `<100` for `webp to png no upload`. The latter belongs on the same page as a workflow detail. |
| `batch webp to png` | Hold | Revisit after testing a batch workflow | The tested website flow processes one image. Bulk searchers expect multiple files and a combined export. Verify a working batch flow before promising it. |

The first conversion sample included dedicated pages from CloudConvert, Canva, FreeConvert, and Adobe. The narrower sample included tools that explicitly offer conversion without uploading. Existing competition makes the new URL a focused user-experience test. Privacy alone offers little differentiation. [CloudConvert converter](https://cloudconvert.com/webp-to-png) · [Convert Town no-upload tool](https://convert.town/webp-to-png) · [Ahrefs head query](https://ahrefs.com/keyword-generator/?country=us&input=webp%20to%20png%20converter) · [Ahrefs narrower query](https://ahrefs.com/keyword-generator/?country=us&input=webp%20to%20png%20no%20upload)

The Google observations are a single browser sample with US and English parameters. The Ahrefs figures are estimates reported as bands.

## Live capability check

I opened a 32 × 24 lossless WebP with fully transparent, partially transparent, and opaque areas on the live site. I selected **Browser PNG** and downloaded the export. The result decoded as PNG, retained the input dimensions, and matched the alpha value at every pixel. The existing editor initially selected MozJPEG for this input, so a PNG preset would remove an actual setup step. [Input WebP](fixtures/webp-to-png-input.webp) · [Exported PNG](fixtures/webp-to-png-output.png) · [Browser PNG encoder metadata](https://raw.githubusercontent.com/GoogleChromeLabs/squoosh/dev/src/features/encoders/browserPNG/shared/meta.ts)

## Build brief

- **URL** `/webp-to-png/`
- **Title** WebP to PNG Converter | Squoosh
- **H1** Convert WebP to PNG
- **Workflow** Open one WebP, show a preview with PNG already selected, and download the PNG. Reuse the browser encoder and expose the single-file scope in the interface.
- **Reason to use the page** A converter user lands directly on the requested output. A transparent-image example shows what the workflow delivers.
- **Internal link** Add “Convert WebP to PNG” near the homepage editor's format guidance.
- **Primary action** Completed PNG export. Validate common single-file cases and keyboard use. Compare the proportion of opened files that reach PNG export against the existing editor when measurement is available.
- **Search check** After publication and indexing, check query-to-page assignment, impressions, and clicks for both groups in Search Console. Revisit the decision if both URLs start competing for the broad compression query or the preset does not improve completion.
