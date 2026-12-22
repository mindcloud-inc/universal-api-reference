# GMass: List Sample Bounces

Retrieves sample bounces from your GMass account.

```
POST https://connect.mindcloud.co/v2/universal/apps/gMass/actions/list-sample-bounces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GMass `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gMass/actions/list-sample-bounces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gMass/actions/list-sample-bounces/run', {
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
      "BounceMessage": "string",
      "CampaignID": 1,
      "EmailAddress": "ava@example.com",
      "TimeStamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BounceMessage` | string | Bounce reason message. |
| `CampaignID` | number | GMass campaign ID. |
| `EmailAddress` | string | Email address associated with the event. |
| `TimeStamp` | date | Event timestamp. |

## Native endpoint

Through the native GMass API, this operation is `GET /sample/bounces` (base URL `https://api.gmass.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sample-bounces.md) for the provider-specific parameters and requirements.

