# Brand.dev: Retrieve NAICS Code for Any Brand

Retrieves a NAICS code for a brand in Brand.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/retrieve-naics-code-for-any-brand/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/retrieve-naics-code-for-any-brand/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/retrieve-naics-code-for-any-brand/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | string | yes | Brand name or domain to classify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "codes": [
        [
          {}
        ]
      ],
      "domain": "string",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `codes[]` | array<object> |  |
| `codes[].code` | string |  |
| `codes[].confidence` | string |  |
| `codes[].name` | string |  |
| `domain` | string |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Brand.dev API, this operation is `GET /brand/naics` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-naics-code-for-any-brand.md) for the provider-specific parameters and requirements.

