# <img src="https://images.mindcloud.co/apps/icons/the-color_1778005492640.png" alt="The Color logo" width="28" height="28"> The Color: Universal API

Identify colors, convert color formats, and generate color schemes using The Color API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/theColor/latest
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.thecolorapi.com/
- **Vendor API docs:** https://www.thecolorapi.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate Color Scheme By CMYK](actions/generate-color-scheme-by-cmyk.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theColor/actions/generate-color-scheme-by-cmyk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cmyk": "100,58,0,33"
  }
}'
```

## Actions (8)

### Color

| Action | Operation | Description |
| --- | --- | --- |
| [Identify Color By CMYK](actions/identify-color-by-cmyk.md) | read | Identifies a color in The Color by CMYK value. |
| [Identify Color By Hex](actions/identify-color-by-hex.md) | read | Identifies a color in The Color by hex code. |
| [Identify Color By HSL](actions/identify-color-by-hsl.md) | read | Identifies a color in The Color by HSL value. |
| [Identify Color By RGB](actions/identify-color-by-rgb.md) | read | Identifies a color in The Color by RGB value. |

### Color Scheme

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Color Scheme By CMYK](actions/generate-color-scheme-by-cmyk.md) | read | Generates a color scheme in The Color from a CMYK seed. |
| [Generate Color Scheme By Hex](actions/generate-color-scheme-by-hex.md) | read | Generates a color scheme in The Color from a hex seed. |
| [Generate Color Scheme By HSL](actions/generate-color-scheme-by-hsl.md) | read | Generates a color scheme in The Color from an HSL seed. |
| [Generate Color Scheme By RGB](actions/generate-color-scheme-by-rgb.md) | read | Generates a color scheme in The Color from an RGB seed. |

