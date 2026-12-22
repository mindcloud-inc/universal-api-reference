# Smoove: List Contact Lists

Retrieves contact lists from Smoove.

```
POST https://connect.mindcloud.co/v2/universal/apps/smoove/actions/list-contact-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smoove `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smoove/actions/list-contact-lists/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smoove/actions/list-contact-lists/run', {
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
| `fields` | string | no |  |
| `includeContactsCount` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactsCount": 1,
      "description": "string",
      "id": 1,
      "name": "Ava Chen",
      "permissions": {
        "allowsUsersToSubscribe": true,
        "allowsUsersToUnsubscribe": true,
        "isPortal": true,
        "isPublic": true
      },
      "publicDescription": "string",
      "publicName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactsCount` | number |  |
| `description` | string |  |
| `id` | number |  |
| `name` | string |  |
| `permissions.allowsUsersToSubscribe` | boolean |  |
| `permissions.allowsUsersToUnsubscribe` | boolean |  |
| `permissions.isPortal` | boolean |  |
| `permissions.isPublic` | boolean |  |
| `publicDescription` | string |  |
| `publicName` | string |  |

## Native endpoint

Through the native Smoove API, this operation is `GET /v1/Lists` (base URL `https://rest.smoove.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contact-lists.md) for the provider-specific parameters and requirements.

