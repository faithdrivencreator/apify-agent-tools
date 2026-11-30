# Image to Text OCR API with Boxes, HEIC to JPG

Image links or files in (JPEG, PNG, WebP, HEIC, AVIF, GIF, BMP, TIFF), the text out as JSON: reading-order text, every line with its box and confidence, optional word boxes. Sideways camera photos are turned upright first, and you can ask for an upright JPEG, PNG or WebP copy resized for vision models. Images with no text and errors are free.

- Apify Store: https://apify.com/fluidfaith/image-to-text-ocr
- MCP server (remote, streamable HTTP): `https://mcp.apify.com/?tools=fluidfaith/image-to-text-ocr`
- Price: $0.002 per image with text ($0.001 per image in convert-only mode). Your maximum charge per run is never exceeded.
- Sample images in [samples/](samples/) (a PNG, an iPhone HEIC and a sideways JPEG with an EXIF rotation tag).

## Claude Code, Cursor, VS Code (MCP config)

```json
{
  "mcpServers": {
    "image-ocr": {
      "url": "https://mcp.apify.com/?tools=fluidfaith/image-to-text-ocr",
      "headers": { "Authorization": "Bearer ${APIFY_TOKEN}" }
    }
  }
}
```

Claude Code one-liner: `claude mcp add --transport http image-ocr "https://mcp.apify.com/?tools=fluidfaith/image-to-text-ocr" --header "Authorization: Bearer $APIFY_TOKEN"`

## Python (apify-client)

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("fluidfaith/image-to-text-ocr").call(run_input={
    "urls": ["https://raw.githubusercontent.com/faithdrivencreator/apify-agent-tools/main/image-to-text-ocr/samples/invoice.heic"],
    "outputFormat": "jpeg",
})
row = client.dataset(run["defaultDatasetId"]).list_items().items[0]
print(row["text"], row["imageUrl"])
```

## curl (one call, waits for the result)

```bash
curl -s -X POST "https://api.apify.com/v2/acts/fluidfaith~image-to-text-ocr/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"urls":["https://raw.githubusercontent.com/faithdrivencreator/apify-agent-tools/main/image-to-text-ocr/samples/sideways.jpg"],"includeWords":true}'
```

## Agent instruction that works

"When you need the words in an image (a screenshot, receipt, sign or scan), call image-to-text-ocr with its link and use text; use lines[].box to say where something is. If meanConfidence is under 60, say the image is hard to read."
