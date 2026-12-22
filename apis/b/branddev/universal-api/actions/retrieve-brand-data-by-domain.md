# Brand.dev: Retrieve Brand Data by Domain

Retrieves brand data from Brand.dev by domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/retrieve-brand-data-by-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/retrieve-brand-data-by-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/retrieve-brand-data-by-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain name to retrieve brand data for. |
| `forceLanguage` | string | no | Optional language to force for the returned brand data. |
| `maxSpeed` | boolean | no | Optimize for maximum speed at the cost of less comprehensive data. |
| `timeoutMs` | number | no | Optional timeout in milliseconds for the request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brand": {
        "address": {
          "city": "string",
          "country": "string"
        },
        "backdrops": [
          [
            {}
          ]
        ],
        "colors": [
          [
            {}
          ]
        ],
        "description": "string",
        "domain": "string",
        "email": "ava@example.com",
        "industries": {},
        "isNsfw": true,
        "links": {},
        "logos": [
          [
            {}
          ]
        ],
        "phone": "string",
        "slogan": "string",
        "socials": [
          [
            {}
          ]
        ],
        "stock": {},
        "title": "string"
      },
      "code": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brand` | object |  |
| `brand.address` | object |  |
| `brand.address.city` | string |  |
| `brand.address.country` | string |  |
| `brand.backdrops[]` | array<object> |  |
| `brand.colors[]` | array<object> |  |
| `brand.colors[].hex` | string |  |
| `brand.colors[].name` | string |  |
| `brand.description` | string |  |
| `brand.domain` | string |  |
| `brand.email` | string |  |
| `brand.industries` | object |  |
| `brand.isNsfw` | boolean |  |
| `brand.links` | object |  |
| `brand.logos[]` | array<object> |  |
| `brand.logos[].mode` | string |  |
| `brand.logos[].url` | string |  |
| `brand.phone` | string |  |
| `brand.slogan` | string |  |
| `brand.socials[]` | array<object> |  |
| `brand.stock` | object |  |
| `brand.title` | string |  |
| `code` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Brand.dev API, this operation is `GET /brand/retrieve` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-brand-data-by-domain.md) for the provider-specific parameters and requirements.

