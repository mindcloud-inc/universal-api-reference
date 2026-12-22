# HubSpot: List Owners

Retrieves owners from HubSpot.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-owners/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-owners/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-owners/run', {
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
| `email` | string | no | The email address of the owner to return. |
| `archived` | boolean | no | Whether to return archived owners. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": 1,
      "userIdIncludingInactive": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the owner is archived. |
| `createdAt` | date | When the owner was created. |
| `email` | string | The owner's email address. |
| `firstName` | string | The owner's first name. |
| `id` | string | The owner record ID. |
| `lastName` | string | The owner's last name. |
| `type` | string | The owner type. |
| `updatedAt` | date | When the owner was last updated. |
| `userId` | number | The owner's user ID. |
| `userIdIncludingInactive` | number | The owner's user ID including inactive users. |

## Native endpoint

Through the native HubSpot API, this operation is `GET crm/v3/owners/` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-owners.md) for the provider-specific parameters and requirements.

