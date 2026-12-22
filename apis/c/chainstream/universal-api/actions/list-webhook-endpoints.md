# Chainstream: List Webhook Endpoints

Retrieves webhook endpoints from Chainstream.

```
POST https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/list-webhook-endpoints/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chainstream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/list-webhook-endpoints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/list-webhook-endpoints/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Number of results per page Default: `100`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `iterator` | string | no | Pagination iterator |
| `order` | string | no | Ordering direction for paginated endpoint listing Default: `descending`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "channels": [
            [
              "string"
            ]
          ],
          "createdAt": "string",
          "description": "string",
          "disabled": true,
          "id": "string",
          "updatedAt": "string",
          "url": "https://example.com"
        }
      ],
      "done": true,
      "iterator": "string",
      "prevIterator": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].channels[]` | array<string> |  |
| `data[].createdAt` | string |  |
| `data[].description` | string |  |
| `data[].disabled` | boolean |  |
| `data[].id` | string |  |
| `data[].updatedAt` | string |  |
| `data[].url` | string |  |
| `done` | boolean |  |
| `iterator` | string |  |
| `prevIterator` | string |  |

## Native endpoint

Through the native Chainstream API, this operation is `GET /v2/webhook/endpoint` (base URL `https://api.chainstream.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhook-endpoints.md) for the provider-specific parameters and requirements.

