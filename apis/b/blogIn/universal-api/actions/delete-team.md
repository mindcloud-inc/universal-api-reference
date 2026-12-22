# BlogIn: Delete Team

Deletes an existing team from BlogIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/delete-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlogIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/delete-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/delete-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The ID of the team to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approved": true,
      "id": 1,
      "name": "Ava Chen",
      "position": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approved` | boolean |  |
| `id` | number |  |
| `name` | string |  |
| `position` | number |  |

## Native endpoint

Through the native BlogIn API, this operation is `DELETE /teams/:id` (base URL `https://blogin.co/api/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-team.md) for the provider-specific parameters and requirements.

