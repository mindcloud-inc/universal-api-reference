# NobelSMS: List Contacts

Retrieves contacts from NobelSMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NobelSMS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/list-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `blacklisted` | number | no | Blacklist flag. |
| `firstName` | string | no | First name. |
| `lastName` | string | no | Last name. |
| `phone` | string | no | Phone number. |
| `tagIds` | string | no | Comma-separated list of tag IDs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blacklisted": 1,
      "comments": "string",
      "first_name": "Ava",
      "id": 1,
      "last_name": "Chen",
      "phone": "string",
      "tag_ids": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blacklisted` | number |  |
| `comments` | string |  |
| `first_name` | string |  |
| `id` | number |  |
| `last_name` | string |  |
| `phone` | string |  |
| `tag_ids` | string |  |

## Native endpoint

Through the native NobelSMS API, this operation is `GET /contact` (base URL `https://api.nobelsms.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

