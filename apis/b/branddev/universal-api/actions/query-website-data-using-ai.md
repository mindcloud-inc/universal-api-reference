# Brand.dev: Query Website Data Using AI

Retrieves website answers using AI in Brand.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/query-website-data-using-ai/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/query-website-data-using-ai/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataToExtract[]": [
      {}
    ],
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/query-website-data-using-ai/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataToExtract[]": [{}],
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
| `dataToExtract[]` | array<object> | yes | Array of data points to extract from the website. |
| `domain` | string | yes | Domain name to analyze. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataExtracted": [
        [
          {}
        ]
      ],
      "domain": "string",
      "status": "string",
      "urlsAnalyzed": [
        [
          "https://example.com"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataExtracted[]` | array<object> |  |
| `dataExtracted[].datapointName` | string |  |
| `dataExtracted[].datapointValue` | string |  |
| `domain` | string |  |
| `status` | string |  |
| `urlsAnalyzed[]` | array<string> |  |

## Native endpoint

Through the native Brand.dev API, this operation is `POST /brand/ai/query` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-website-data-using-ai.md) for the provider-specific parameters and requirements.

