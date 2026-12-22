# Columns AI: Download Graph Image

Downloads a graph image from Columns AI by visual ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/columnsAI/actions/download-graph-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Columns AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/columnsAI/actions/download-graph-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "U6tALuJ3cTdPFw"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/columnsAI/actions/download-graph-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "U6tALuJ3cTdPFw"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Columns visual ID whose image should be downloaded. Example: `U6tALuJ3cTdPFw`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | PNG byte array returned from Columns. |
| `type` | string | Raw binary container type returned by the runtime for the image response. |

## Native endpoint

Through the native Columns AI API, this operation is `GET /sdk/image/:id` (base URL `https://columns.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-graph-image.md) for the provider-specific parameters and requirements.

