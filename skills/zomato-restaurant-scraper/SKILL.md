---
name: zomato-restaurant-scraper
description: "Use when the user wants to find restaurants in a city. Runs the Zomato Restaurant Scraper & API - City, Cuisine, Contact Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Zomato Restaurant Scraper & API - City, Cuisine, Contact

Scrape Zomato city pages into restaurant records: name, phone, address, cuisines, rating, cost for two. India, UAE and Southeast Asia cities.

Follow this plan. It is the README prompt, in the user's words:

> Find restaurants in a city with Zomato Restaurant Scraper (anshumanatrey/zomato-restaurant-scraper).
> 1. Ask me for the city, the kind of listing and the cuisine, and confirm.
> 2. Run ONE scrape. No test runs, no repeats.
> 3. Fetch every restaurant the run returns, not just the first page, and show them all: I pay for each one. For each: name, cuisine, rating, cost for two, address, phone and link.

## Using the tool

- The `zomato-restaurant-scraper` MCP server (`https://mcp.apify.com?tools=anshumanatrey/zomato-restaurant-scraper`) runs the Apify actor `anshumanatrey/zomato-restaurant-scraper`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- No Apify account yet: https://apify.com/anshumanatrey/zomato-restaurant-scraper?fpr=free-access (Try for free: $5 of free usage every month, no card).
