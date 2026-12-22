# Endear: List Users



```
POST https://connect.mindcloud.co/v2/universal/apps/endear/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Endear `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/endear/actions/list-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/endear/actions/list-users/run', {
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
| `variables.first` | number | no | First for the Endear GraphQL operation. |
| `variables.after` | string | no | After for the Endear GraphQL operation. |
| `variables.search` | string | no | Search for the Endear GraphQL operation. |
| `variables.byStatus` | string | no | By Status for the Endear GraphQL operation. |
| `variables.type` | string | no | Type for the Endear GraphQL operation. |
| `variables.memberOfTeamIds[]` | array<string> | no | Member Of Team Ids for the Endear GraphQL operation. |
| `variables.byAvailability` | string | no | By Availability for the Endear GraphQL operation. |
| `variables.hasProfilePicture` | boolean | no | Has Profile Picture for the Endear GraphQL operation. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.sortBy` | string | no | Sort By for the Endear GraphQL operation. |
| `variables.sortDir` | string | no | Sort Dir for the Endear GraphQL operation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cursor": "string",
      "id": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cursor` | string |  |
| `id` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Endear API, this operation is `POST /graphql` (base URL `https://api.endearhq.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

