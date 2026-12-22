# The Color: Generate Color Scheme By HSL

Generates a color scheme in The Color from an HSL seed.

```
POST https://connect.mindcloud.co/v2/universal/apps/theColor/actions/generate-color-scheme-by-hsl/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Color `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theColor/actions/generate-color-scheme-by-hsl/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hsl": "215,100%,34%"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theColor/actions/generate-color-scheme-by-hsl/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hsl": "215,100%,34%"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hsl` | string | yes | Valid HSL seed color, such as 215,100%,34% or hsl(215,100%,34%). Default: `215,100%,34%`. |
| `mode` | list<string> | no | Scheme mode to generate from the seed color. One of: `analogic`, `analogic-complement`, `complement`, `monochrome`, `monochrome-dark`, `monochrome-light`, `quad`, `triad`. Default: `monochrome`. |
| `count` | number | no | Number of colors to return. Default: `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {
        "schemes": {},
        "self": "https://example.com"
      },
      "colors": [
        [
          {}
        ]
      ],
      "count": "string",
      "image": {
        "bare": "https://example.com",
        "named": "https://example.com"
      },
      "mode": "string",
      "seed": {
        "hex": {
          "value": "string"
        },
        "name": {
          "value": "Ava Chen"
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
| `_links.schemes` | object | Links for alternate scheme modes. |
| `_links.self` | string | Self link for this scheme. |
| `colors[]` | array<object> | Generated colors in the scheme. |
| `count` | string | Number of colors returned by the API. |
| `image.bare` | string | SVG scheme image URL without names. |
| `image.named` | string | SVG scheme image URL with names. |
| `mode` | string | Scheme mode used for generation. |
| `seed` | object | Seed color used to generate the scheme. |
| `seed.hex.value` | string | Seed hex value. |
| `seed.name.value` | string | Seed color name. |

## Native endpoint

Through the native The Color API, this operation is `GET /scheme` (base URL `https://www.thecolorapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-color-scheme-by-hsl.md) for the provider-specific parameters and requirements.

