# Campaign Monitor: Get Segment Details

Retrieves details for a Campaign Monitor segment.

```
POST https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/get-segment-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campaign Monitor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/get-segment-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "segmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/get-segment-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "segmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `segmentId` | string | yes | Campaign Monitor segment identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeSubscribers": 1,
      "listId": "string",
      "ruleGroups": [
        {}
      ],
      "segmentId": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeSubscribers` | number | Number of active subscribers currently matching the segment. |
| `listId` | string | List identifier associated with the segment. |
| `ruleGroups` | array<object> | Segment rule groups defined in Campaign Monitor. |
| `segmentId` | string | Campaign Monitor segment identifier. |
| `title` | string | Segment title. |

## Native endpoint

Through the native Campaign Monitor API, this operation is `GET /segments/:segmentId.json` (base URL `https://api.createsend.com/api/v3.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-segment-details.md) for the provider-specific parameters and requirements.

