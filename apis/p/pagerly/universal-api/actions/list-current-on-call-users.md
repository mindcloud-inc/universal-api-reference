# Pagerly: List Current On-Call Users

Retrieves current on-call users from Pagerly.

```
POST https://connect.mindcloud.co/v2/universal/apps/pagerly/actions/list-current-on-call-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pagerly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagerly/actions/list-current-on-call-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamName": "Select a Pagerly team"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pagerly/actions/list-current-on-call-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamName": "Select a Pagerly team"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamName` | string | yes | Exact Pagerly team name to query for current on-call users. Example: `Select a Pagerly team`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "id": "string",
      "imageUrl": "https://example.com",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Current on-call user email address. |
| `id` | string | Pagerly user identifier. |
| `imageUrl` | string | Current on-call user avatar image URL when present. |
| `name` | string | Current on-call user name. |

## Native endpoint

Through the native Pagerly API, this operation is `GET /o/currentusers` (base URL `https://api.pagerly.io/pagerly`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-current-on-call-users.md) for the provider-specific parameters and requirements.

