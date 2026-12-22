# Klenty: List User Cadences

Retrieves user cadences from Klenty.

```
POST https://connect.mindcloud.co/v2/universal/apps/klenty/actions/list-user-cadences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Klenty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/klenty/actions/list-user-cadences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/klenty/actions/list-user-cadences/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | Team member email address whose cadences should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdDate": "string",
      "id": "string",
      "isActive": true,
      "name": "Ava Chen",
      "owner": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdDate` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `name` | string |  |
| `owner` | string |  |

## Native endpoint

Through the native Klenty API, this operation is `GET /cadences` (base URL `https://api.klenty.com/apis/v1/user/{{credentials.username}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-cadences.md) for the provider-specific parameters and requirements.

