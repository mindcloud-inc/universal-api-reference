# Zoho Campaigns: List Segment Contacts

Retrieves contacts from a Zoho Campaigns segment.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-segment-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Campaigns `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-segment-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cvid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-segment-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cvid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cvid` | string | yes | Segment ID (`cvid`) to read contacts from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedTime": "string",
      "companyname": "Ava Chen",
      "contactEmail": "ava@example.com",
      "firstname": "Ava",
      "lastname": "Chen",
      "phone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedTime` | string | When the contact was added to the segment. |
| `companyname` | string | Segment contact company name. |
| `contactEmail` | string | Segment contact email address. |
| `firstname` | string | Segment contact first name. |
| `lastname` | string | Segment contact last name. |
| `phone` | string | Segment contact phone number. |

## Native endpoint

Through the native Zoho Campaigns API, this operation is `GET /getsegmentcontacts` (base URL `https://campaigns.zoho.com/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-segment-contacts.md) for the provider-specific parameters and requirements.

