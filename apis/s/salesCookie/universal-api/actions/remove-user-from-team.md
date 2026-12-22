# Sales Cookie: Remove User From Team

Removes a user from a team in Sales Cookie.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesCookie/actions/remove-user-from-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sales Cookie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesCookie/actions/remove-user-from-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "systemUserId": "string",
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesCookie/actions/remove-user-from-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "systemUserId": "string",
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `systemUserId` | string | yes | System user ID of the user to remove. |
| `teamId` | string | yes | Team ID to remove the user from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "systemUserId": "string",
      "teamId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `systemUserId` | string |  |
| `teamId` | string |  |

## Native endpoint

Through the native Sales Cookie API, this operation is `POST /Api/DeleteTeamMember` (base URL `https://salescookie.com/app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-user-from-team.md) for the provider-specific parameters and requirements.

