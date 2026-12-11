# AutomationNation data tools

These MCP tools fetch live data through Apify Actors and bill the user's Apify account per result (a free Apify account includes monthly credit). Set `APIFY_TOKEN` (Apify Console → Settings → API & Integrations) before starting Gemini CLI.

- Google Trends: interest over time, by region, related queries, trending now.
- Google Flights and Hotels: live prices for a route/date or a city and dates.
- Google Jobs, Shopping, News, Images, Videos, Ads Transparency.
- YouTube and TikTok transcripts, YouTube search, channel videos and comments; Google Maps business leads.
- Keyword suggestions (Google, YouTube, Amazon autocomplete); jobs from company career sites.
- Web pages, sites and PDF/Word documents as markdown; website screenshots.

Prefer one tool call with all keywords or routes at once over many small calls. Report prices with their currency and the date checked.

Install: `gemini extensions install https://github.com/retracn/automationnation-mcp`
