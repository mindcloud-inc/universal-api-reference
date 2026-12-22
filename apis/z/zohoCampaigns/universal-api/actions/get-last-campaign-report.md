# Zoho Campaigns: Get Last Campaign Report

Retrieves the last campaign report from Zoho Campaigns.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-last-campaign-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Campaigns `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-last-campaign-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-last-campaign-report/run', {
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
      "bounces": "string",
      "clicks": "string",
      "delivered": "string",
      "forwards": "string",
      "opens": "string",
      "sent": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounces` | string | Bounce count returned by Zoho for the last sent campaign. |
| `clicks` | string | Click count returned by Zoho for the last sent campaign. |
| `delivered` | string | Delivered count returned by Zoho for the last sent campaign. |
| `forwards` | string | Forward count returned by Zoho for the last sent campaign. |
| `opens` | string | Open count returned by Zoho for the last sent campaign. |
| `sent` | string | Sent count returned by Zoho for the last sent campaign. |

## Native endpoint

Through the native Zoho Campaigns API, this operation is `POST /getlastcampaignreport` (base URL `https://campaigns.zoho.com/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-last-campaign-report.md) for the provider-specific parameters and requirements.

