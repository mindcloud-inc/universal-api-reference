# Reka Vision: Get Feature Catalog (V2)

Retrieves the feature catalog from Reka Vision.

```
POST https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/get-feature-catalog-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reka Vision `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/get-feature-catalog-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/get-feature-catalog-v2/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "dependsOn": [
        "string"
      ],
      "description": "string",
      "name": "Ava Chen",
      "note": "string",
      "produces": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dependsOn` | array<string> |  |
| `description` | string |  |
| `name` | string |  |
| `note` | string |  |
| `produces` | array<string> |  |

## Native endpoint

Through the native Reka Vision API, this operation is `GET /v2/features` (base URL `https://vision-agent.api.reka.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-feature-catalog-v2.md) for the provider-specific parameters and requirements.

