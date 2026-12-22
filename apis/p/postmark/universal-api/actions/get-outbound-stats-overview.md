# Postmark: Get Outbound Stats Overview

Retrieves outbound stats overview from Postmark.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-outbound-stats-overview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-outbound-stats-overview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-outbound-stats-overview/run', {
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
      "Bounced": 1,
      "BounceRate": 1,
      "Opens": 1,
      "Sent": 1,
      "SMTPAPIErrors": 1,
      "SpamComplaints": 1,
      "TotalClicks": 1,
      "UniqueOpens": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Bounced` | number |  |
| `BounceRate` | number |  |
| `Opens` | number |  |
| `Sent` | number |  |
| `SMTPAPIErrors` | number |  |
| `SpamComplaints` | number |  |
| `TotalClicks` | number |  |
| `UniqueOpens` | number |  |

## Native endpoint

Through the native Postmark API, this operation is `GET /stats/outbound` (base URL `https://api.postmarkapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-outbound-stats-overview.md) for the provider-specific parameters and requirements.

