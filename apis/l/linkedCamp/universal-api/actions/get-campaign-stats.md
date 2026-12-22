# LinkedCamp: Get Campaign Stats



```
POST https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/get-campaign-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkedCamp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/get-campaign-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/get-campaign-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | Campaign identifier. |
| `userId` | string | no | Optional user identifier for stats. |
| `range` | string | no | Optional date range for stats. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accepted": 1,
      "campaignId": "string",
      "completed": 1,
      "engagements": 1,
      "failed": 1,
      "opportunities": 1,
      "processed": 1,
      "queue": 1,
      "replied": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accepted` | number | Accepted connection count. |
| `campaignId` | string | Campaign identifier. |
| `completed` | number | Completed record count. |
| `engagements` | number | Total campaign engagements. |
| `failed` | number | Failed record count. |
| `opportunities` | number | Opportunity count. |
| `processed` | number | Processed campaign records. |
| `queue` | number | Queued campaign records. |
| `replied` | number | Reply count. |
| `total` | number | Total leads or records counted for the campaign. |

## Native endpoint

Through the native LinkedCamp API, this operation is `GET /campaigns/:campaignId/stats` (base URL `https://api.linkedcamp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-stats.md) for the provider-specific parameters and requirements.

