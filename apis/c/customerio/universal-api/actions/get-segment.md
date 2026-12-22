# Customer.io: Get Segment

Retrieves a segment from Customer.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/customerio/actions/get-segment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Customer.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customerio/actions/get-segment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "segmentId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customerio/actions/get-segment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "segmentId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `segmentId` | list<number> | yes | The identifier for the segment to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conditions": {},
      "createdAt": 1,
      "deduplicateId": "string",
      "description": "string",
      "id": 1,
      "name": "Ava Chen",
      "progress": 1,
      "state": "string",
      "tags": [
        "string"
      ],
      "type": "string",
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conditions` | object | The segment conditions object. |
| `createdAt` | number | The segment creation timestamp. |
| `deduplicateId` | string | The segment deduplication identifier. |
| `description` | string | The segment description. |
| `id` | number | The identifier for a segment. |
| `name` | string | The segment name. |
| `progress` | number | The segment processing progress. |
| `state` | string | The segment state. |
| `tags` | array<string> | The tags assigned to the segment. |
| `type` | string | The segment type. |
| `updatedAt` | number | The segment update timestamp. |

## Native endpoint

Through the native Customer.io API, this operation is `GET /v1/segments/:segment_id` (base URL `https://api.customer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-segment.md) for the provider-specific parameters and requirements.

