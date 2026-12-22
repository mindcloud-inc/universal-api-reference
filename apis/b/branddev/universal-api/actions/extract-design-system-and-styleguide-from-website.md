# Brand.dev: Extract Design System and Styleguide from Website

Retrieves website styleguide data from Brand.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-design-system-and-styleguide-from-website/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-design-system-and-styleguide-from-website/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-design-system-and-styleguide-from-website/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `directUrl` | string | no | Specific URL to fetch the styleguide from directly. |
| `domain` | string | no | Domain name to extract a styleguide from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "domain": "string",
      "status": "string",
      "styleguide": {
        "colors": {
          "accent": "string",
          "background": "string",
          "text": "string"
        },
        "components": {
          "button": {
            "primary": {
              "backgroundColor": "string"
            }
          },
          "card": {
            "backgroundColor": "string"
          }
        },
        "elementSpacing": {},
        "mode": "string",
        "shadows": {},
        "typography": {
          "headings": {
            "h1": {
              "fontFamily": "string"
            }
          },
          "p": {
            "fontFamily": "string"
          }
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `domain` | string |  |
| `status` | string |  |
| `styleguide` | object |  |
| `styleguide.colors` | object |  |
| `styleguide.colors.accent` | string |  |
| `styleguide.colors.background` | string |  |
| `styleguide.colors.text` | string |  |
| `styleguide.components` | object |  |
| `styleguide.components.button` | object |  |
| `styleguide.components.button.primary` | object |  |
| `styleguide.components.button.primary.backgroundColor` | string |  |
| `styleguide.components.card` | object |  |
| `styleguide.components.card.backgroundColor` | string |  |
| `styleguide.elementSpacing` | object |  |
| `styleguide.mode` | string |  |
| `styleguide.shadows` | object |  |
| `styleguide.typography` | object |  |
| `styleguide.typography.headings` | object |  |
| `styleguide.typography.headings.h1` | object |  |
| `styleguide.typography.headings.h1.fontFamily` | string |  |
| `styleguide.typography.p` | object |  |
| `styleguide.typography.p.fontFamily` | string |  |

## Native endpoint

Through the native Brand.dev API, this operation is `GET /brand/styleguide` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-design-system-and-styleguide-from-website.md) for the provider-specific parameters and requirements.

