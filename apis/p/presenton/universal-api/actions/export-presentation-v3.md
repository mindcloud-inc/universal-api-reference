# Presenton: Export Presentation V3



```
POST https://connect.mindcloud.co/v2/universal/apps/presenton/actions/export-presentation-v3/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Presenton `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/presenton/actions/export-presentation-v3/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "exportAs": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/presenton/actions/export-presentation-v3/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "exportAs": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The presentation ID to export. |
| `exportAs` | string | yes | Export format such as pptx or pdf. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditsConsumed": 1,
      "editPath": "string",
      "path": "string",
      "presentationId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsConsumed` | number |  |
| `editPath` | string |  |
| `path` | string |  |
| `presentationId` | string |  |

## Native endpoint

Through the native Presenton API, this operation is `POST /api/v3/presentation/export` (base URL `https://api.presenton.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-presentation-v3.md) for the provider-specific parameters and requirements.

