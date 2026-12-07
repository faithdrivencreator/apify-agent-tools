# Brand Kit Extractor: Logo, Colors & Fonts from URL

A website link (or bare domain) in, one JSON brand kit out: the logo (checked to load, with its size, plus a white version for dark backgrounds when the site has one), favicon and app icons, brand colors with roles (primary, accent, background, text) and WCAG contrast, heading and body fonts with Google Fonts links, the OG image, the site's own social pages and W3C design tokens (DTCG). Read from the site's real HTML and CSS, no browser. Unreachable, blocked and non-HTML sites are free.

- Apify Store: https://apify.com/fluidfaith/brand-kit-extractor
- MCP server (remote, streamable HTTP): `https://mcp.apify.com/?tools=fluidfaith/brand-kit-extractor`
- Price: $0.0015 per site. Your maximum charge per run is never exceeded.

## Claude Code, Cursor, VS Code (MCP config)

```json
{
  "mcpServers": {
    "brand-kit": {
      "url": "https://mcp.apify.com/?tools=fluidfaith/brand-kit-extractor",
      "headers": { "Authorization": "Bearer ${APIFY_TOKEN}" }
    }
  }
}
```

Claude Code one-liner: `claude mcp add --transport http brand-kit "https://mcp.apify.com/?tools=fluidfaith/brand-kit-extractor" --header "Authorization: Bearer $APIFY_TOKEN"`

## Python (apify-client)

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("fluidfaith/brand-kit-extractor").call(run_input={"urls": ["https://www.python.org", "mozilla.org"]})
for kit in client.dataset(run["defaultDatasetId"]).iterate_items():
    if kit["status"] == "OK":
        print(kit["name"], kit["logo"] and kit["logo"]["url"], kit["colors"]["primary"], kit["fonts"]["heading"])
    else:
        print(kit["url"], kit["error"])
```

## curl (one call, waits for the result)

```bash
curl -s -X POST "https://api.apify.com/v2/acts/fluidfaith~brand-kit-extractor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"urls":["https://www.python.org"]}'
```

## Use the design tokens

`designTokens` is DTCG JSON (`{"color":{"primary":{"$type":"color","$value":"#..."}},"font":{...}}`). Save it as `tokens.json` and feed it to Style Dictionary, Tokens Studio, or map it into a Tailwind theme.

## Agent instruction that works

"Before making anything for a company (an ad, slide, carousel, email or page), call brand-kit-extractor with its website. Use colors.primary for buttons and highlights, colors.background and colors.text for the page, contrast.bestTextOnPrimary for text on primary, fonts.heading and fonts.body for type, and logo.url (or logoForDarkBackgrounds.url on dark backgrounds)."
