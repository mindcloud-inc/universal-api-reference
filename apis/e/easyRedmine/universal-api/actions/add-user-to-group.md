# Easy Redmine: Add User To Group

Adds a user to a group in Easy Redmine.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyRedmine/actions/add-user-to-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easy Redmine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyRedmine/actions/add-user-to-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "userIds[]": [
      1
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyRedmine/actions/add-user-to-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "userIds[]": [1]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the group to add users to. |
| `userIds[]` | array<number> | yes | IDs of users to add to the group. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "success": true,
      "userIds": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `success` | boolean |  |
| `userIds` | array<number> |  |

## Native endpoint

Through the native Easy Redmine API, this operation is `POST /groups/:id/users.json` (base URL `https://3f73561b8b.bigus-e5.easy8.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-user-to-group.md) for the provider-specific parameters and requirements.

