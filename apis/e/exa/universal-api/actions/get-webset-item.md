# Exa: Get Webset Item

Retrieves a webset item from Exa.

```
POST https://connect.mindcloud.co/v2/universal/apps/exa/actions/get-webset-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Exa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exa/actions/get-webset-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webset": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exa/actions/get-webset-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webset": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webset` | string | yes | The id or externalId of the Webset |
| `id` | string | yes | The id of the Webset item |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "enrichments": {
        "enrichmentId": "string",
        "format": "string",
        "object": "string",
        "reasoning": "string",
        "references": "string",
        "result": "string",
        "status": "string"
      },
      "evaluations": "string",
      "id": "string",
      "object": "string",
      "properties": {},
      "source": "string",
      "sourceId": "string",
      "updatedAt": "string",
      "websetId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `enrichments` | array<object> |  |
| `enrichments.enrichmentId` | string |  |
| `enrichments.format` | string |  |
| `enrichments.object` | string |  |
| `enrichments.reasoning` | string |  |
| `enrichments.references` | string |  |
| `enrichments.result` | string |  |
| `enrichments.status` | string |  |
| `evaluations` | string |  |
| `id` | string |  |
| `object` | string |  |
| `properties` | object |  |
| `source` | string |  |
| `sourceId` | string |  |
| `updatedAt` | string |  |
| `websetId` | string |  |

## Native endpoint

Through the native Exa API, this operation is `GET /websets/v0/websets/:webset/items/:id` (base URL `https://api.exa.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webset-item.md) for the provider-specific parameters and requirements.

