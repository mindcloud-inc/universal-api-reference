# Zoho Campaigns: List Campaign Reports

Retrieves campaign reports from Zoho Campaigns.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-campaign-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Campaigns `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-campaign-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignKey": "f70c4878c4a47169407e63917ad24497"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-campaign-reports/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignKey": "f70c4878c4a47169407e63917ad24497"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignKey` | string | yes | Campaign key from a recent-campaign response. Example: `f70c4878c4a47169407e63917ad24497`. |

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
| `bounces` | string | Bounce count returned by Zoho for the campaign. |
| `clicks` | string | Click count returned by Zoho for the campaign. |
| `delivered` | string | Delivered count returned by Zoho for the campaign. |
| `forwards` | string | Forward count returned by Zoho for the campaign. |
| `opens` | string | Open count returned by Zoho for the campaign. |
| `sent` | string | Sent count returned by Zoho for the campaign. |

## Native endpoint

Through the native Zoho Campaigns API, this operation is `GET /campaignreports` (base URL `https://campaigns.zoho.com/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaign-reports.md) for the provider-specific parameters and requirements.

