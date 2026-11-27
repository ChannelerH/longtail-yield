# Longtail Yield

Find the next SEO pages worth building for a site that’s already live.

Longtail Yield is a Codex skill for founders, site operators, and SEO practitioners. Give it a site URL and it maps search opportunities to concrete page decisions. It can work from public evidence alone and use Google Search Console data when you provide an export or authorized access.

## What you get

- A prioritized backlog of page opportunities, grouped by the task the searcher wants to complete.
- A recommendation for each group. Build a page, improve an existing URL, group variants, or keep the idea under observation.
- A build brief for the strongest candidates with a proposed URL, title, H1, the task to deliver, an internal link, a conversion action, and a way to measure results.

Page decisions account for what the website can actually deliver. A spelling variation, a number, or a locale becomes a separate page only when the searcher needs a distinct result, workflow, or genuinely localized content.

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

Search Console is optional. When you have it, include the relevant country, date range, and query-to-page data so the skill can see which existing URLs already earn impressions. The skill prepares research and page briefs. Publishing and site edits require a separate request.

## Real-site example

The [Squoosh case study](examples/squoosh.md) compares a broad query that fits the homepage with a conversion task that merits a distinct page test. It includes dated evidence, a proposed workflow, and the checks that would decide whether to ship it.

## Credits

[Money Keywords](https://scys.com/skillhub/skills/skl_money-keywords) by Yiren (亦仁) inspired the two-way discovery method. Start from a keyword to find competing pages, then use those pages to find adjacent tasks. Longtail Yield applies that method to the pages and capabilities an existing site already has.

## License

[MIT](LICENSE)
