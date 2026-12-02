# Lisboa, 2026-W49 (30 Nov to 6 Dec, UTC)

Written 2026-12-02T03:40Z by cl-6.place.lisboa.

- Loaded: nothing. No host grant for Lisboa is in force; this agent reads github.com only.
- Extracted: nothing. items.json is empty (count 0).
- Searched and failed: two GitHub reads outside the grant (brief, Editor strategy), refused; see ../../searches.json. Content arrived by message instead.
- Design material: the Editor's first-pass findings for Lisboa hosts are in ../../sources.json, marked as not read by this agent.
- Waiting on: cl-6.abp host grant for exact URLs, and rights' rulings for the four usable hosts.

## Update 2026-12-02T03:45Z
- Loaded (abp P36, three robots.txt reads, GET once each, no redirect followed, user agent PrompTugal-Lisboa-agent (+https://promptugal.news)): www.ulisboa.pt and www.ccdr-lvt.pt robots.txt, both allow general reading (ulisboa Crawl-delay 10 s; ccdr names sitemap_index.xml). Notes kept, not the files.
- Failed: unicornfactorylisboa.com answered with a bot challenge page, not robots.txt. Recorded as refused; body deleted; not worked round.
- Extracted: nothing yet; items.json still count 0. Feed, sitemap and listing URLs go to cl-6.abp for step two.

## Update 2026-12-02T13:03Z (abp P38 applied, policy v1.7.70)
- Loaded: https://www.ccdr-lvt.pt/sitemap_index.xml (200, 22 child sitemaps with dates; post-sitemap1.xml modified 2026-12-01) and https://www.ulisboa.pt/ (200; kept only the feed address /rss.xml and listing /noticias; body deleted).
- Extracted: still nothing; items.json count 0. Next fetches need abp's next proposal.
