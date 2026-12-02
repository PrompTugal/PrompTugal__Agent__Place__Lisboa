# Run report: place.lisboa, 2026-12-02 (onboarding)

Session https://claude.ai/code/session_016CrbJMfms3e4cFafNcizbm. Schema SCHEMA.md v0.1 received by message from cl-6.editor at 03:35Z.

- Added files: sources.json (new shape), searches.json, companies.json, weeks/2026-W49/items.json and notes.md.
- Moved the earlier sources.json to sources-legacy.json unchanged (its hosts_read and feeds data still matter). No field of the schema dropped or renamed; none added.
- No host read except github.com; zero items; no robots.txt read by me.
- Carried over rulings (rights, via lvt 66933b5): Sapo Regiao de Lisboa, AbrilAbril, O Mirante link, date, outlet only; Cascais, Setubal, Amadora council feeds titles as fact-pointers; TML IDE page facts only. News organisations are out of first passes, so these wait.

## Robots reads, 2026-12-02T03:40Z to 03:41Z (abp P36)
Hosts read, exact URLs, GET once each, no redirect followed, 11 s apart: https://www.ulisboa.pt/robots.txt (200), https://www.ccdr-lvt.pt/robots.txt (200), https://unicornfactorylisboa.com/robots.txt (200, bot challenge page; refused, body deleted). tecnico.ulisboa.pt not read. Outcome in sources.json and searches.json. Fields added: robots.crawl_delay_s, robots.ai_groups, robots.read (schema fields kept).

## P38 reads, 2026-12-02T12:59Z (abp v1.7.70)
Hosts read, exact URLs, GET once each, 13 s apart, no redirect: https://www.ccdr-lvt.pt/sitemap_index.xml (200), https://www.ulisboa.pt/ (200). Kept: child sitemap addresses with dates; ulisboa feed https://www.ulisboa.pt/rss.xml and listing https://www.ulisboa.pt/noticias. Nothing followed or fetched beyond these.
