# Zoho Campaigns: List Contacts

Retrieves contacts from a Zoho Campaigns list.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Campaigns `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listkey": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listkey": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listkey` | list<string> | yes | Mailing list key to read contacts from. |
| `sort` | list<string> | no | Sort direction for the returned contacts. One of: `asc`, `desc`. |
| `status` | list<string> | no | Contact status bucket to include in the results. One of: `active`, `bounce`, `mostrecent`, `recent`, `unsub`. |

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
      "phone": "string",
      "zuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedTime` | string |  |
| `companyname` | string |  |
| `contactEmail` | string |  |
| `firstname` | string |  |
| `lastname` | string |  |
| `phone` | string |  |
| `zuid` | string |  |

## Native endpoint

Through the native Zoho Campaigns API, this operation is `GET /getlistsubscribers` (base URL `https://campaigns.zoho.com/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

