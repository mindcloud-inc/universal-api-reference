# SuperSend: Get Campaign Sequence

Retrieves a campaign sequence from SuperSend.

```
POST https://connect.mindcloud.co/v2/universal/apps/superSend/actions/get-campaign-sequence/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superSend/actions/get-campaign-sequence/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superSend/actions/get-campaign-sequence/run', {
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
| `id` | string | yes | Resource ID (UUID) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign_id": "string",
      "edges": [
        {
          "id": "string",
          "source": "string",
          "sourceHandle": "string",
          "target": "string",
          "type": "string"
        }
      ],
      "nodes": [
        {
          "data": {},
          "id": "string",
          "position": {
            "x": 1,
            "y": 1
          },
          "style": {
            "height": 1,
            "minHeight": 1,
            "minWidth": 1,
            "width": 1
          },
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign_id` | string |  |
| `edges[].id` | string |  |
| `edges[].source` | string |  |
| `edges[].sourceHandle` | string |  |
| `edges[].target` | string |  |
| `edges[].type` | string |  |
| `nodes[].data` | object |  |
| `nodes[].id` | string |  |
| `nodes[].position.x` | number |  |
| `nodes[].position.y` | number |  |
| `nodes[].style.height` | number |  |
| `nodes[].style.minHeight` | number |  |
| `nodes[].style.minWidth` | number |  |
| `nodes[].style.width` | number |  |
| `nodes[].type` | string |  |

## Native endpoint

Through the native SuperSend API, this operation is `GET /campaigns/{id}/sequence` (base URL `https://api.supersend.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-sequence.md) for the provider-specific parameters and requirements.

