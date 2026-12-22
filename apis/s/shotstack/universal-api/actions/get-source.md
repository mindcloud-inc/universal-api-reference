# Shotstack: Get Source



```
POST https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/get-source/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shotstack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/get-source/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/get-source/run', {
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
| `id` | string | yes | The Shotstack source ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "attributes": {
          "duration": 1,
          "fps": 1,
          "height": 1,
          "id": "string",
          "input": "string",
          "outputs": {},
          "source": "string",
          "status": "string",
          "width": 1
        },
        "id": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.attributes.duration` | number | Source duration in seconds when available. |
| `data.attributes.fps` | number | Source frame rate when available. |
| `data.attributes.height` | number | Source height in pixels when available. |
| `data.attributes.id` | string | Source identifier from the attributes object. |
| `data.attributes.input` | string | Original source URL. |
| `data.attributes.outputs` | object | Generated output transformations for the source. |
| `data.attributes.source` | string | Resolved source file URL. |
| `data.attributes.status` | string | Current source ingestion status. |
| `data.attributes.width` | number | Source width in pixels when available. |
| `data.id` | string | Source identifier. |
| `data.type` | string | Resource type for the source. |

## Native endpoint

Through the native Shotstack API, this operation is `GET /ingest/v1/sources/:id` (base URL `https://api.shotstack.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-source.md) for the provider-specific parameters and requirements.

