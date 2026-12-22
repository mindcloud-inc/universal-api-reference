# MoreApp: List Invites

Retrieves invites from MoreApp.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/list-invites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoreApp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/list-invites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "209321"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/list-invites/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "209321"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | MoreApp customer identifier. Default: `209321`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customerId": 1,
      "emailAddress": "ava@example.com",
      "expiresAt": "string",
      "grants": [
        {}
      ],
      "groups": [
        "string"
      ],
      "id": "string",
      "settings": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customerId` | number |  |
| `emailAddress` | string |  |
| `expiresAt` | string |  |
| `grants` | array<object> |  |
| `groups` | array<string> |  |
| `id` | string |  |
| `settings` | object |  |
| `status` | string |  |

## Native endpoint

Through the native MoreApp API, this operation is `GET /api/v2/customers/{{customerId}}/invites` (base URL `https://api.moreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-invites.md) for the provider-specific parameters and requirements.

