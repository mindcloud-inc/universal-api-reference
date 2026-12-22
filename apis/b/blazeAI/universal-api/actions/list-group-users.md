# Blaze AI: List Group Users

Retrieves users from a Blaze AI group.

```
POST https://connect.mindcloud.co/v2/universal/apps/blazeAI/actions/list-group-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blaze AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blazeAI/actions/list-group-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspace_id": "994619",
    "group_id": "994233"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blazeAI/actions/list-group-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspace_id": "994619",
      "group_id": "994233"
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
| `workspace_id` | number | yes | Default: `994619`. |
| `group_id` | number | yes | Default: `994233`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "firstName": "Ava",
          "id": 1,
          "lastName": "Chen"
        }
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].firstName` | string |  |
| `data[].id` | number |  |
| `data[].lastName` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Blaze AI API, this operation is `GET /api/v1/w/:workspace_id/groups/:group_id/users` (base URL `https://api.blaze.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-group-users.md) for the provider-specific parameters and requirements.

