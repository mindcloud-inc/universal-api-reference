# Zoho Campaigns: Get Campaign Details

Retrieves campaign details from Zoho Campaigns.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-campaign-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Campaigns `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-campaign-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-campaign-details/run', {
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
| `campaignType` | string | no | Campaign type for the selected campaign. One of: `0`, `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "associatedMailingLists": [
        {}
      ],
      "campaignDetails": [
        {}
      ],
      "campaignStatus": "string",
      "code": "string",
      "segmentsInfo": [
        {}
      ],
      "status": "string",
      "totalSubscribersCount": 1,
      "url": "https://example.com",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `associatedMailingLists` | array<object> | Mailing lists associated with the campaign. |
| `campaignDetails` | array<object> | Detailed Zoho campaign payload. |
| `campaignStatus` | string | Campaign status. |
| `code` | string | Provider response code. |
| `segmentsInfo` | array<object> | Segment information for the campaign. |
| `status` | string | Provider status. |
| `totalSubscribersCount` | number | Total subscribers currently associated with the campaign. |
| `url` | string | Provider endpoint identifier. |
| `version` | string | Provider API version. |

## Native endpoint

Through the native Zoho Campaigns API, this operation is `GET /getcampaigndetails` (base URL `https://campaigns.zoho.com/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-details.md) for the provider-specific parameters and requirements.

