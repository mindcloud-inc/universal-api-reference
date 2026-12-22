# Zoho Campaigns: Get Total Contacts

Retrieves total contacts from a Zoho Campaigns list.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-total-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Campaigns `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-total-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listKey": "34715a953809d0b01f02e6548dcf32a2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/get-total-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listKey": "34715a953809d0b01f02e6548dcf32a2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listKey` | string | yes | Mailing list key to count subscribers for. Example: `34715a953809d0b01f02e6548dcf32a2`. |
| `status` | string | no | Subscriber status to count. One of: `0`, `1`, `2`, `3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "noOfContacts": 1,
      "status": "string",
      "uri": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Provider response code. |
| `noOfContacts` | number | Total number of contacts in the mailing list. |
| `status` | string | Provider status for the request. |
| `uri` | string | Provider endpoint identifier. |
| `version` | string | Provider API version. |

## Native endpoint

Through the native Zoho Campaigns API, this operation is `GET /listsubscriberscount` (base URL `https://campaigns.zoho.com/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-total-contacts.md) for the provider-specific parameters and requirements.

