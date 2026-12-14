# Apify agent tools by Fluid Faith Solutions

Small, dependable tools for AI agents, hosted on Apify and usable as remote MCP servers from Claude, ChatGPT, Cursor, VS Code, n8n and LangChain. JSON in, JSON out, pay per event, failed items are free and your maximum charge per run is never exceeded.

| Tool | What it does | MCP URL | Price |
|---|---|---|---|
| [Carousel & Social Image Generator](https://apify.com/fluidfaith/carousel-social-image-generator) | Slide text and a brand in: Instagram carousel, LinkedIn, story, X, YouTube and Open Graph images as PNG or JPEG links, plus a carousel PDF; text auto-fits | `https://mcp.apify.com/?tools=fluidfaith/carousel-social-image-generator` | $0.002 per slide |
| [Brand Kit Extractor: Logo, Colors & Fonts](https://apify.com/fluidfaith/brand-kit-extractor) | Website in: logo (checked, with size), favicon and app icons, brand colors with roles and WCAG contrast, fonts, OG image and design tokens | `https://mcp.apify.com/?tools=fluidfaith/brand-kit-extractor` | $0.0015 per site |
| [Image to Text OCR with Boxes, HEIC to JPG](https://apify.com/fluidfaith/image-to-text-ocr) | Text from any image (JPEG, PNG, WebP, HEIC, AVIF) with line boxes and confidence; HEIC to upright JPG | `https://mcp.apify.com/?tools=fluidfaith/image-to-text-ocr` | $0.002 per image with text |
| [Mobile Website Test](https://apify.com/fluidfaith/mobile-qa-gate) | PASS or FAIL per page on today's phones (iPhone, Galaxy, Pixel) with screenshots | `https://mcp.apify.com/?tools=fluidfaith/mobile-qa-gate` | $0.01 per page per phone |
| [PageSpeed & Lighthouse Audit](https://apify.com/fluidfaith/lighthouse-gate) | Lighthouse scores, Core Web Vitals, axe accessibility issues, PASS/FAIL and top fixes | `https://mcp.apify.com/?tools=fluidfaith/lighthouse-gate` | $0.02 per URL per form factor |
| [Mermaid, Graphviz & Chart to PNG, SVG or PDF](https://apify.com/fluidfaith/mermaid-chart-renderer) | Diagram or chart code (Mermaid, Graphviz, Vega-Lite, Chart.js, SVG) to a PNG, SVG or PDF link, with error lines when the code is wrong | `https://mcp.apify.com/?tools=fluidfaith/mermaid-chart-renderer` | $0.003 per diagram |
| [Visual Regression Test & Screenshot Diff](https://apify.com/fluidfaith/visual-diff-gate) | Two pages (production vs preview) on desktop and phone: percent changed, changed regions, diff image, PASS or FAIL | `https://mcp.apify.com/?tools=fluidfaith/visual-diff-gate` | $0.005 per page pair per viewport |
| [Video Frame Extractor: Keyframes, Scenes & ffprobe](https://apify.com/fluidfaith/media-probe) | ffprobe metadata, frames, scene cuts, contact sheet, loudness and MP3 from direct video or audio links | `https://mcp.apify.com/?tools=fluidfaith/media-probe` | $0.001 per frame |
| [PDF to Markdown & Text Extractor with Tables](https://apify.com/fluidfaith/pdf-to-markdown-tables) | PDF, Word, PowerPoint, Excel to Markdown plus tables as JSON rows, OCR for scans | `https://mcp.apify.com/?tools=fluidfaith/pdf-to-markdown-tables` | $0.002 per page |

Load several at once: `https://mcp.apify.com/?tools=fluidfaith/carousel-social-image-generator,fluidfaith/brand-kit-extractor,fluidfaith/image-to-text-ocr,fluidfaith/mermaid-chart-renderer,fluidfaith/visual-diff-gate,fluidfaith/mobile-qa-gate,fluidfaith/lighthouse-gate,fluidfaith/pdf-to-markdown-tables,fluidfaith/media-probe`

Each folder has copy-paste examples (MCP config, Python, JavaScript, LangChain) and the `server.json` used for the official MCP Registry.

Auth: an Apify API token (`Authorization: Bearer <token>`) or Apify OAuth. Use `APIFY_TOKEN` from your environment; never commit it.

Found a bug or want a check added? Open an issue here.

License: MIT (examples in this repo).
