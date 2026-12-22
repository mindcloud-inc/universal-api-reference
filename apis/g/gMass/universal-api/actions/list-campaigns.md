# GMass: List Campaigns

Retrieves GMass campaigns and their aggregate statistics.

```
POST https://connect.mindcloud.co/v2/universal/apps/gMass/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GMass `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gMass/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gMass/actions/list-campaigns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignId": 1,
      "creationTime": "2026-05-07T12:00:00.000Z",
      "friendlyName": "Ava Chen",
      "fromLine": "string",
      "stage": 1,
      "statistics": {
        "blocks": 1,
        "bounces": 1,
        "clicks": 1,
        "opens": 1,
        "recipients": 1,
        "replies": 1,
        "unsubscribes": 1
      },
      "status": "string",
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | number |  |
| `creationTime` | date |  |
| `friendlyName` | string |  |
| `fromLine` | string |  |
| `stage` | number |  |
| `statistics.blocks` | number |  |
| `statistics.bounces` | number |  |
| `statistics.clicks` | number |  |
| `statistics.opens` | number |  |
| `statistics.recipients` | number |  |
| `statistics.replies` | number |  |
| `statistics.unsubscribes` | number |  |
| `status` | string |  |
| `subject` | string |  |

## Native endpoint

Through the native GMass API, this operation is `GET /campaigns` (base URL `https://api.gmass.co/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

