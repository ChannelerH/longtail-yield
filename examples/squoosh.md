# Squoosh SEO page opportunities

- **Input site** [squoosh.app](https://squoosh.app/)
- **Site stage assumption** High-authority established site (`GoogleChromeLabs`, growth mode without Search Console access)
- **Market and date** US English, 2026-11-27
- **Goal** Help more searchers complete an image task, using tools the site can already deliver.

This independent example uses public pages, a dated Google results sample, Ahrefs free volume bands, and a conversion test on the live site. Search Console and conversion data were unavailable. The page decisions are proposals.

> **Authority caveat:** Squoosh is backed by a high-authority domain. For a new or low-authority website, a SERP dominated by CloudConvert, Canva, FreeConvert, and Adobe would normally be held or deferred until softer SERP gaps (such as recent indie sites or mismatched results) are found.

## Page decisions

| Priority and action | Page and URL | Primary and related keywords | US monthly search volume | Reason and target action |
|---|---|---|---|---|
| 1. Improve existing page | Image compressor, `/` | `online image compressor`, `compress image online` | Unverified | The broad query calls for an interactive compressor. Squoosh's homepage was the fifth visible organic result in the sample for the primary keyword. Zero-API reuse; improve opening copy and keep the upload action prominent. |
| 2. Pilot one focused page | WebP to PNG converter, `/webp-to-png/` | `webp to png converter`, `convert webp to png online`, `webp to png no upload` | `>1,000` for the primary keyword, `<100` for `webp to png no upload`, remaining variant unverified | A fixed PNG preset removes an actual setup step (live-verified on transparent WebP, zero extra API cost). Keep the no-upload variant on the same page to avoid doorway sprawl; measure completed PNG exports. |
| Hold | Batch conversion, URL pending | `batch webp to png` | Unverified | The tested workflow processes one image. Bulk searchers expect multiple files and a combined export. Verify a batch workflow before proposing a page. |

The first conversion sample included dedicated pages from CloudConvert, Canva, FreeConvert, and Adobe. The narrower sample included tools that explicitly offer conversion without uploading. Existing competition makes the new URL a focused user-experience test suitable only for a domain that can compete on that SERP; privacy alone offers little differentiation. [CloudConvert converter](https://cloudconvert.com/webp-to-png) · [Convert Town no-upload tool](https://convert.town/webp-to-png) · [Ahrefs head query](https://ahrefs.com/keyword-generator/?country=us&input=webp%20to%20png%20converter) · [Ahrefs narrower query](https://ahrefs.com/keyword-generator/?country=us&input=webp%20to%20png%20no%20upload)

The Google observations are a single browser sample with US and English parameters. The Ahrefs figures are estimates reported as bands.

## Site inventory

Squoosh's homepage opens a browser-based image editor. It already lets users open an image, compare output settings, and download the result. A visit to `/editor` redirected to the homepage. The sampled paths `/webp-to-png/` and `/sitemap.xml` showed a page-not-found screen on the review date. [Live site](https://squoosh.app/) · [Project source](https://github.com/GoogleChromeLabs/squoosh)

## Live capability check

I opened a 32 × 24 lossless WebP with fully transparent, partially transparent, and opaque areas on the live site. I selected **Browser PNG** and downloaded the export. The result decoded as PNG, retained the input dimensions, and matched the alpha value at every pixel. The existing editor initially selected MozJPEG for this input, so a PNG preset would remove an actual setup step. [Input WebP](fixtures/webp-to-png-input.webp) · [Exported PNG](fixtures/webp-to-png-output.png) · [Browser PNG encoder metadata](https://raw.githubusercontent.com/GoogleChromeLabs/squoosh/dev/src/features/encoders/browserPNG/shared/meta.ts)

## Build brief

- **URL** `/webp-to-png/`
- **Title** WebP to PNG Converter | Squoosh
- **H1** Convert WebP to PNG
- **Distinct workflow & cost tier** Open one WebP, show a preview with PNG already selected, and download the PNG. Zero extra server/API cost (reuses the client-side browser encoder) and exposes the single-file scope clearly in the interface.
- **Verifiable facts & sample** Show exact single-file local processing scope, lossless alpha preservation, and a real transparent WebP-to-PNG example that both searchers and AI search engines can verify.
- **Internal link** Add “Convert WebP to PNG” near the homepage editor's format guidance.
- **Primary action** Completed PNG export. Validate common single-file cases and keyboard use. Compare the proportion of opened files that reach PNG export against the existing editor when measurement is available.
- **Search check** After publication and indexing, check query-to-page assignment, impressions, and clicks for both groups in Search Console. Revisit the decision if both URLs start competing for the broad compression query or the preset does not improve completion.
