# Stencil: Get Airtable Image Generation Status



```
POST https://connect.mindcloud.co/v2/universal/apps/stencil/actions/get-airtable-image-generation-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stencil `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stencil/actions/get-airtable-image-generation-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stencil/actions/get-airtable-image-generation-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `id` | string | yes | Airtable action ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionTitle": "string",
      "baseId": "string",
      "status": "string",
      "tableName": "Ava Chen",
      "viewName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionTitle` | string |  |
| `baseId` | string |  |
| `status` | string |  |
| `tableName` | string |  |
| `viewName` | string |  |

## Native endpoint

Through the native Stencil API, this operation is `GET /v1/airtables/:id` (base URL `https://api.usestencil.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-airtable-image-generation-status.md) for the provider-specific parameters and requirements.

