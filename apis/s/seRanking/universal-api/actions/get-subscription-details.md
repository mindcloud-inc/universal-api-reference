# SE Ranking Data: Get Subscription Details

Retrieves subscription details from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-subscription-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-subscription-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-subscription-details/run', {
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
      "subscriptionInfo": {
        "expiratonDate": "string",
        "startDate": "string",
        "status": "string",
        "unitsLeft": "string",
        "unitsLimit": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `subscriptionInfo` | object |  |
| `subscriptionInfo.expiratonDate` | string |  |
| `subscriptionInfo.startDate` | string |  |
| `subscriptionInfo.status` | string |  |
| `subscriptionInfo.unitsLeft` | string |  |
| `subscriptionInfo.unitsLimit` | string |  |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /account/subscription` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscription-details.md) for the provider-specific parameters and requirements.

