# Zoho Campaigns: Get Campaign Recipients Data

Retrieves campaign recipient data from Zoho Campaigns.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-campaign-recipients-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Campaigns `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-campaign-recipients-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignKey": "f70c4878c4a47169407e63917ad24497",
    "action": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-campaign-recipients-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignKey": "f70c4878c4a47169407e63917ad24497",
      "action": "0"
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
| `action` | string | yes | Recipient subset to fetch for the campaign. One of: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyname": "Ava Chen",
      "contactemailaddress": "ava@example.com",
      "contactid": "string",
      "contactstatus": "string",
      "firstname": "Ava",
      "lastname": "Chen",
      "phone": "string",
      "sentdate": "string",
      "sentTime": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyname` | string | Recipient company name. |
| `contactemailaddress` | string | Recipient email address. |
| `contactid` | string | Zoho contact identifier. |
| `contactstatus` | string | Zoho contact status for the recipient. |
| `firstname` | string | Recipient first name. |
| `lastname` | string | Recipient last name. |
| `phone` | string | Recipient phone number. |
| `sentdate` | string | Formatted sent date returned by Zoho. |
| `sentTime` | string | Sent timestamp in epoch milliseconds. |
| `timezone` | string | Recipient timezone string when available. |

## Native endpoint

Through the native Zoho Campaigns API, this operation is `POST /getcampaignrecipientsdata` (base URL `https://campaigns.zoho.com/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-recipients-data.md) for the provider-specific parameters and requirements.

