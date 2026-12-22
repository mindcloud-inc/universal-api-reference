# Exa: Cancel Webset Enrichment

Cancels a running webset enrichment in Exa.

```
POST https://connect.mindcloud.co/v2/universal/apps/exa/actions/cancel-webset-enrichment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Exa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exa/actions/cancel-webset-enrichment/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exa/actions/cancel-webset-enrichment/run', {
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
| `id` | string | yes | The id of the Enrichment |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "description": "string",
      "format": "string",
      "id": "string",
      "instructions": "string",
      "metadata": "string",
      "object": "string",
      "options": "string",
      "status": "string",
      "title": "string",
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
| `description` | string |  |
| `format` | string |  |
| `id` | string |  |
| `instructions` | string |  |
| `metadata` | string |  |
| `object` | string |  |
| `options` | string |  |
| `status` | string |  |
| `title` | string |  |
| `updatedAt` | string |  |
| `websetId` | string |  |

## Native endpoint

Through the native Exa API, this operation is `POST /websets/v0/websets/:webset/enrichments/:id/cancel` (base URL `https://api.exa.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-webset-enrichment.md) for the provider-specific parameters and requirements.

