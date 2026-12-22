# Selzy: Get Campaign Common Stats

Retrieves common campaign stats from Selzy.

```
POST https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-campaign-common-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Selzy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-campaign-common-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-campaign-common-stats/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {
        "clicked_all": 1,
        "clicked_unique": 1,
        "delivered": 1,
        "read_all": 1,
        "read_unique": 1,
        "sent": 1,
        "spam": 1,
        "total": 1,
        "unsubscribed": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result.clicked_all` | number |  |
| `result.clicked_unique` | number |  |
| `result.delivered` | number |  |
| `result.read_all` | number |  |
| `result.read_unique` | number |  |
| `result.sent` | number |  |
| `result.spam` | number |  |
| `result.total` | number |  |
| `result.unsubscribed` | number |  |

## Native endpoint

Through the native Selzy API, this operation is `POST getCampaignCommonStats` (base URL `https://api.selzy.com/en/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-common-stats.md) for the provider-specific parameters and requirements.

