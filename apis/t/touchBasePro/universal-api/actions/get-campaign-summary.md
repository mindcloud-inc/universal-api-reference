# TouchBasePro: Get Campaign Summary

Retrieves a campaign summary from TouchBasePro.

```
POST https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-campaign-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TouchBasePro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-campaign-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-campaign-summary/run', {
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
      "bounced": 1,
      "clicks": 1,
      "forwards": 1,
      "likes": 1,
      "mentions": 1,
      "recipients": 1,
      "spamComplaints": 1,
      "totalOpened": 1,
      "uniqueOpened": 1,
      "unsubscribed": 1,
      "webVersionTextUrl": "https://example.com",
      "webVersionUrl": "https://example.com",
      "worldviewUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounced` | number |  |
| `clicks` | number |  |
| `forwards` | number |  |
| `likes` | number |  |
| `mentions` | number |  |
| `recipients` | number |  |
| `spamComplaints` | number |  |
| `totalOpened` | number |  |
| `uniqueOpened` | number |  |
| `unsubscribed` | number |  |
| `webVersionTextUrl` | string |  |
| `webVersionUrl` | string |  |
| `worldviewUrl` | string |  |

## Native endpoint

Through the native TouchBasePro API, this operation is `GET /email/campaigns/{campaignId}/summary` (base URL `https://api.touchbasepro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-summary.md) for the provider-specific parameters and requirements.

