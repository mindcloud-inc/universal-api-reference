# LaGrowthMachine: Get Campaign Stats

Retrieves campaign stats from LaGrowthMachine.

```
POST https://connect.mindcloud.co/v2/universal/apps/laGrowthMachine/actions/get-campaign-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaGrowthMachine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laGrowthMachine/actions/get-campaign-stats/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/laGrowthMachine/actions/get-campaign-stats/run', {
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
| `campaignId` | string | yes | Campaign ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audienceSize": 1,
      "campaignId": "string",
      "completed": 1,
      "converted": 1,
      "started": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audienceSize` | number | Campaign audience size. |
| `campaignId` | string | Campaign identifier. |
| `completed` | number | Completed lead count. |
| `converted` | number | Converted lead count. |
| `started` | number | Started lead count. |

## Native endpoint

Through the native LaGrowthMachine API, this operation is `GET /campaigns/:campaignId/stats` (base URL `https://apiv2.lagrowthmachine.com/flow`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-stats.md) for the provider-specific parameters and requirements.

