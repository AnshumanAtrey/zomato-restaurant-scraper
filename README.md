# Zomato Restaurant Scraper & API - City, Cuisine, Contact

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-246DFF?style=for-the-badge)](https://apify.com/anshumanatrey/zomato-restaurant-scraper?fpr=free-access) [![Add to Claude](https://img.shields.io/badge/Add%20to-Claude-D97757?style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zomato%20Restaurant%20Scraper&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fzomato-restaurant-scraper) [![API examples](https://img.shields.io/badge/API-examples-24292F?style=for-the-badge)](examples)

This repo is the public home of the [Zomato Restaurant Scraper & API - City, Cuisine, Contact](https://apify.com/anshumanatrey/zomato-restaurant-scraper?fpr=free-access) actor on Apify: its docs, API examples in [`examples/`](examples), MCP setup and issues. The actor runs on Apify; its source code is private.
In Gemini CLI: `gemini extensions install https://github.com/AnshumanAtrey/zomato-restaurant-scraper` (asks for your Apify API token). Links to apify.com on this page carry a referral code that credits the author.

📦 **Docs and examples:** [github.com/AnshumanAtrey/zomato-restaurant-scraper](https://github.com/AnshumanAtrey/zomato-restaurant-scraper)


Scrape restaurant listings from [Zomato](https://www.zomato.com) by city and cuisine. Get structured records with **name, phone, address, cuisines, rating, and cost for two**, with no Zomato account required.

Built for B2B sales teams, food-tech researchers, ghost-kitchen operators, lead-gen agencies, and competitor intelligence.

**⚡ Start in 60 seconds**

**[1] → Get a free Apify account:** [Create account](https://apify.com/anshumanatrey/zomato-restaurant-scraper?fpr=free-access) (referral link: it credits this actor's author and costs you nothing). $5 of free usage every month, no card.

**[2] → Connect it to your AI**, signed in with that same Apify account.

One click:

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zomato%20Restaurant%20Scraper&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fzomato-restaurant-scraper) [![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=zomato-restaurant-scraper&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS96b21hdG8tcmVzdGF1cmFudC1zY3JhcGVyIn0%3D) [![Add to LM Studio](https://img.shields.io/badge/Add_to-LM_Studio-4338CA?style=for-the-badge&logo=lmstudio&logoColor=white)](https://lmstudio.ai/install-mcp?name=zomato-restaurant-scraper&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS96b21hdG8tcmVzdGF1cmFudC1zY3JhcGVyIn0%3D) [![Add to Kiro](https://img.shields.io/badge/Add_to-Kiro-7C3AED?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTEyIDIuNWE3LjUgNy41IDAgMCAwLTcuNSA3LjV2MTAuNmwyLjUtMS42IDIuNSAxLjYgMi41LTEuNiAyLjUgMS42IDIuNS0xLjYgMi41IDEuNlYxMEE3LjUgNy41IDAgMCAwIDEyIDIuNXpNOS4zIDExLjVhMS4zIDEuMyAwIDEgMSAwLTIuNiAxLjMgMS4zIDAgMCAxIDAgMi42em01LjQgMGExLjMgMS4zIDAgMSAxIDAtMi42IDEuMyAxLjMgMCAwIDEgMCAyLjZ6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white)](https://kiro.dev/launch/mcp/add?name=zomato-restaurant-scraper&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fzomato-restaurant-scraper%22%7D)

One command:

- ![Claude Code](https://img.shields.io/badge/Claude_Code-1_command-1F1A17?style=for-the-badge&logo=claude&logoColor=D97757) `/plugin install zomato-restaurant-scraper --marketplace AnshumanAtrey/zomato-restaurant-scraper` (the tool plus a skill with the plan below), or `claude mcp add --transport http zomato-restaurant-scraper "https://mcp.apify.com?tools=anshumanatrey/zomato-restaurant-scraper"`; then run `/mcp` to sign in
- ![Codex](https://img.shields.io/badge/Codex-1_command-111111?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNmw2IDYtNiA2IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPHBhdGggZD0iTTEyLjUgMThoNy41IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8%2BPC9zdmc%2B&logoColor=white) `codex mcp add zomato-restaurant-scraper --url "https://mcp.apify.com?tools=anshumanatrey/zomato-restaurant-scraper"`, then `codex mcp login zomato-restaurant-scraper`
- ![VS Code](https://img.shields.io/badge/VS_Code-1_command-0078D4?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTE3LjUgMi41IDkgMTAuMyA0LjcgNyAzIDcuOXY4LjJsMS43LjlMOSAxMy43bDguNSA3LjggMy41LTEuN1Y0LjJ6TTUgMTQuOVY5LjFsMyAyLjl6bTEyLjMgMS44TDEyIDEybDUuMy00Ljd6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white) `code --add-mcp '{"name":"zomato-restaurant-scraper","type":"http","url":"https://mcp.apify.com?tools=anshumanatrey/zomato-restaurant-scraper"}'`, then start it from MCP: List Servers and sign in
- ![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-1_command-1A56DB?style=for-the-badge&logo=googlegemini&logoColor=white) `gemini extensions install https://github.com/AnshumanAtrey/zomato-restaurant-scraper`

By hand:

- **Claude**, if the button opens Connectors without a form: Add → Add custom connector → paste the URL below → Add → sign in to Apify
- ![ChatGPT](https://img.shields.io/badge/Add_to-ChatGPT-0F0F0F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNS41QTIuNSAyLjUgMCAwIDEgNi41IDNoMTFBMi41IDIuNSAwIDAgMSAyMCA1LjV2OGEyLjUgMi41IDAgMCAxLTIuNSAyLjVIMTBsLTUgNHYtNC4yQTIuNSAyLjUgMCAwIDEgNCAxMy41eiIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D&logoColor=white) Plugins → Add → Add custom MCP server → paste the URL below, OAuth → tick "I understand" → Create as a plugin → sign in to Apify (a work account may need its admin to allow custom servers)
- ![Perplexity](https://img.shields.io/badge/Add_to-Perplexity-1A7F8E?style=for-the-badge&logo=perplexity&logoColor=white) Computer → Plugins → Add custom → Import plugin from GitHub → paste `https://github.com/AnshumanAtrey/zomato-restaurant-scraper` → sign in to Apify
- **Any other AI app:** add a remote MCP server with `https://mcp.apify.com?tools=anshumanatrey/zomato-restaurant-scraper`
- **Apify AI or Apify's MCP server:** ask for `anshumanatrey/zomato-restaurant-scraper` by its ID

**[3] → Paste this prompt**:

```text
Find restaurants in a city with Zomato Restaurant Scraper (anshumanatrey/zomato-restaurant-scraper).
1. Ask me for the city, the kind of listing and the cuisine, and confirm.
2. Run ONE scrape. No test runs, no repeats.
3. Fetch every restaurant the run returns, not just the first page, and show them all: I pay for each one. For each: name, cuisine, rating, cost for two, address, phone and link.
```

🛠 Something off? [Open an issue](https://apify.com/anshumanatrey/zomato-restaurant-scraper/issues/open?fpr=free-access) → we reply within hours.

## Quick start

1. **Pick a City** from the dropdown (Bangalore, Delhi NCR, Mumbai, Dubai, Singapore, etc., 40 cities)
2. **Pick a Listing Type** (Best, All, Dinner, Breakfast)
3. **Optionally pick a Cuisine** filter (Biryani, Pizza, North Indian, Chinese, etc., 24 options)
4. **Set how many restaurants** you want (default 50, up to 1000)
5. Click **Run**

A 50-restaurant scan takes one to one and a half minutes on Apify at the default 1 GB of memory (63 to 90 seconds in three runs, 2026-10-30).

## What you get

Each restaurant is pushed as one dataset record:

| Field | Example |
|---|---|
| `name` | Truffles |
| `url` | https://www.zomato.com/bangalore/truffles-st-marks-road-central-bangalore/info |
| `slug` | truffles-st-marks-road-central-bangalore |
| `phone` | +91 80 4111 2400 |
| `address` | 22, St Marks Road, Bangalore |
| `cuisines` | American, Burger, Continental |
| `rating` | 4.5 |
| `costForTwo` | ₹800 |
| `city` | bangalore |
| `area` | Central Bangalore |
| `timestamp` | 2026-05-22T09:43:18Z |

A final `summary` record reports `restaurantsScraped`, `restaurantsFound`, `failures`, `duration`, and `sourceUrls`.

## Common use cases

### Build a B2B restaurant lead list
Pick `Mumbai`, `Best restaurants`, `maxRestaurants: 200`. Export the CSV. You now have 200 verified phone numbers + addresses for outreach.

### Scrape a specific cuisine in a specific city
Pick `Hyderabad`, `All restaurants`, `Cuisine: Biryani`, `maxRestaurants: 100`.

### Scrape a city not in the dropdown
Use the **Custom city** field under "Advanced overrides". Type `Tirunelveli`, `Erode`, `Coorg`, `Manali`, `Madurai`, `Varanasi`, and it is converted to the right Zomato URL.

### Scrape a category not in the dropdown
Use the **Custom cuisine** field. `Momos`, `Kebab`, `Hyderabadi`, `Awadhi` all work.

### Scrape an exact Zomato URL you already have
Paste it into **Custom URL** under "Advanced overrides". Overrides every other dropdown.

## Inputs

### Main fields

- **City**: Pick from 40 Zomato cities across India, UAE, Qatar, Oman, Malaysia, Singapore, Philippines, Sri Lanka, Portugal
- **Listing Type**: `Best restaurants` (curated top picks), `All restaurants`, `Dinner spots`, or `Breakfast spots`
- **Cuisine**: Optional filter across 24 cuisine categories, or "Any" for no filter
- **How many restaurants**: Cap on results (1-1000). Start with 20-50 to verify, then scale up
- **Scan depth**:
  - `Quick`: restaurant URLs + names only (fast, cheap, useful for bulk URL lists)
  - `Standard`: full data (phone, address, rating, cost), the default and the pick for B2B leads
  - `Deep`: full data with extra retries for blocked pages (slowest, highest yield)

### Advanced overrides (optional)

- **Custom city**: Type any Zomato city not in the dropdown. Auto-slugified
- **Custom cuisine**: Type any Zomato cuisine category not in the dropdown
- **Custom URL**: Paste any Zomato listing URL to scrape it directly. Overrides everything above

### Runtime

- **Run timeout (seconds)**: Hard kill after this many seconds (default 1800 = 30 min)

## How it works

1. **Listing page**: navigates to the constructed Zomato URL, scrolls to load lazy content, extracts all restaurant detail URLs (handles both `/info` and `/order` URL patterns)
2. **Detail pages**: visits each restaurant page concurrently using fast HTTP fetches (Cheerio), typically 5-10x faster than full browser rendering
3. **Auto-fallback**: if the primary URL returns 0 restaurants, automatically retries `/{city}/restaurants` as a fallback

Uses **Apify Residential Proxy** to avoid rate-limit issues.

## Pricing

**$0.005 per restaurant record.** A typical 50-restaurant scan costs ~$0.26: 50 restaurant records plus the run's one summary record, which is charged as a record too. On paid Apify plans a record is $0.0045 on Scale and $0.004 on Business and above.

| Scan size | Approx cost |
|---|---|
| 20 restaurants | $0.10 |
| 50 restaurants | $0.25 |
| 100 restaurants | $0.50 |
| 500 restaurants | $2.50 |
| 1000 restaurants | $5.00 |

## FAQ

### Does it scrape menu items / dishes?
No, it scrapes restaurant *listings* (name, phone, address, etc.), not menus. For menu data, use a different actor that hits individual restaurant pages with menu rendering.

### Can I scrape "Dahi Puri" or "Tandoor"?
Zomato organizes by **cuisine category**, not by individual dish. Specific dishes like `dahi-puri` don't have their own URL on Zomato. Use a broader category like **Street Food** or **North Indian** instead.

### Can I scrape an entire state like "Tamil Nadu"?
Zomato has no state-level URLs. Pick a specific city instead, e.g., for Tamil Nadu use `Chennai`, `Coimbatore`, or custom-city `Madurai`/`Tirunelveli`.

### Does it work for cities outside the dropdown?
Yes. Use the **Custom city** field with the city name, such as `Erode`, `Coorg`, `Manali`, `Varanasi`, etc. The actor auto-slugifies and auto-falls-back to `/{city}/restaurants` if `/best-restaurants` doesn't exist for that smaller city.

### Why didn't I get any results?
Most likely causes:
- Off-list cuisine combined with quick scan: try `Standard` depth
- City has no listings for that cuisine: try removing the cuisine filter
- Custom URL is malformed: paste it in a browser first to verify

### What about international cities?
Dubai, Abu Dhabi, Sharjah (UAE), Doha (Qatar), Muscat (Oman), Kuala Lumpur (Malaysia), Singapore, Manila, Colombo, Lisbon are in the dropdown. Other Zomato international cities (e.g., Sydney, Auckland) work via the **Custom city** field.

### Is the data accurate / fresh?
Pulled live from Zomato at run time. Phone numbers and addresses are exactly what Zomato displays today. Ratings may lag slightly behind Zomato's internal scoring.

### Is this legal?
Scrapes only publicly visible data on Zomato. You are responsible for complying with Zomato's [Terms of Service](https://www.zomato.com/policies/terms-of-service/), GDPR/DPDP, and local laws. **Don't use phone numbers for mass cold-calling without consent.**

## Output structure

```json
{
  "recordType": "restaurant",
  "name": "Truffles",
  "url": "https://www.zomato.com/bangalore/truffles-st-marks-road-central-bangalore/info",
  "slug": "truffles-st-marks-road-central-bangalore",
  "phone": "+91 80 4111 2400",
  "address": "22, St Marks Road, Bangalore",
  "cuisines": "American, Burger, Continental",
  "rating": "4.5",
  "costForTwo": "₹800",
  "city": "bangalore",
  "area": "Central Bangalore",
  "timestamp": "2026-05-22T09:43:18Z"
}
```

Plus one `summary` record per run:

```json
{
  "recordType": "summary",
  "restaurantsScraped": 50,
  "restaurantsFound": 52,
  "failures": 2,
  "duration": 287,
  "sourceUrls": ["https://www.zomato.com/bangalore/best-restaurants"]
}
```

## Pairs nicely with

Enrich your restaurant lead lists with deeper intel:

- **[Holehe Email OSINT](https://apify.com/anshumanatrey/holehe-email-osint?fpr=free-access)**: After scraping restaurant emails from their websites, check which platforms each restaurant owner is on
- **[NetIntel](https://apify.com/anshumanatrey/netintel?fpr=free-access)**: WHOIS, DNS, SSL, GeoIP of each restaurant's website
- **[Social Analyzer](https://apify.com/anshumanatrey/social-analyzer?fpr=free-access)**: Find a restaurant brand's social media presence across 900+ platforms
- **[theHarvester](https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access)**: Discover all subdomains + emails for a restaurant chain's primary domain
- **[nmap](https://apify.com/anshumanatrey/nmap-scanner?fpr=free-access)**: Network recon (for IT/security workflows, not lead-gen)
- **[Bug Bounty Finder](https://apify.com/anshumanatrey/bug-bounty-finder?fpr=free-access)**: Audit a restaurant chain's disclosure-program coverage

## Credits

Built by [Anshuman Atrey](https://apify.com/anshumanatrey?fpr=free-access) using Apify SDK, Crawlee, Puppeteer, and Cheerio.

## Disclaimer

This scraper accesses publicly available data on Zomato. You are responsible for complying with Zomato's [Terms of Service](https://www.zomato.com/policies/terms-of-service/) and applicable laws in your jurisdiction. Use the data responsibly: avoid mass cold-calling without consent.
