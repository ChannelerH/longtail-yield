# Longtail Yield

Find the next SEO pages worth building for a site that’s already live.

Longtail Yield is a Codex skill for founders, site operators, and SEO practitioners. Give it a site URL and it maps search opportunities to concrete page decisions—accounting for your site's authority stage, real SERP winnability, marginal delivery cost, and verifiable product capability. It works from public evidence alone (including cold-start new sites) and uses Google Search Console data when you provide an export or authorized access.

## What you get

- A ranked recommendation table with the page and URL, primary and related keywords, monthly search volume for the target market (plus global volume when relevant), SERP winnability, the reason to act, and the intended conversion. Volume estimates include their source and date; missing values are labeled and synonyms are never double-counted.
- A decision for each search group: build a page (capped to 1–3 high-conviction additions per round), improve an existing URL, group variants, hold under observation, or reject.
- A build brief for the strongest candidates with a proposed URL, title, H1, the concrete workflow difference vs. existing pages, marginal cost tier, verifiable facts/samples (helpful for both organic conversion and AI search / GEO), an internal link, a conversion action, and acceptance + post-launch checks.

Page decisions account for what the website can actually deliver and afford. First check whether the homepage and flagship pages already capture top synonymous task wording in their Title/H1. Prioritize zero-new-feature pain-point pages (backed by soft SERP spots, live capability proof, and dedicated before/after samples) ahead of net-new feature modules. A spelling variation, file extension, number, or locale becomes a separate page only when the searcher needs a distinct result, workflow, or genuinely localized content—and AI/algorithmic quality claims must be tested on real hard samples before shipping a promise.

## Install in Codex

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/ChannelerH/longtail-yield.git ~/.agents/skills/longtail-yield
```

In Codex, run the skill with a site URL and any market or business context you know.

```text
Use $longtail-yield on https://squoosh.app.
Find the next SEO pages worth building or improving for US English search.
Use public evidence and include a brief for the strongest candidate.
```

Search Console is optional. When you have it, include the relevant country, date range, and query-to-page data so the skill can see which existing URLs already earn impressions. The skill prepares research and page briefs. Publishing, paid keyword API calls, and site edits require separate approval.

## Real-site example

The [Squoosh case study](examples/squoosh.md) compares a broad query that fits the homepage with a conversion task that merits a distinct page test on a high-authority domain. It includes dated evidence, a live capability check, a proposed workflow, and the checks that would decide whether to ship it.

## Credits

[Money Keywords](https://scys.com/skillhub/skills/skl_money-keywords) by Yiren (亦仁) inspired the two-way discovery method. Start from a keyword to find competing pages, then use those pages to find adjacent tasks. Longtail Yield applies that method to the pages and capabilities an existing site already has.

## License

[MIT](LICENSE)
