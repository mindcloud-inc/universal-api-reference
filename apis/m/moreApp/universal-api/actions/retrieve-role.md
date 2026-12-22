# MoreApp: Retrieve Role

Retrieves a role from MoreApp.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/retrieve-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoreApp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/retrieve-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1,
    "roleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/retrieve-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1,
      "roleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes |  |
| `roleId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultOn": "string",
      "id": "string",
      "name": "Ava Chen",
      "permissions": [
        "string"
      ],
      "readOnly": true,
      "translatableKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultOn` | string |  |
| `id` | string |  |
| `name` | string |  |
| `permissions` | array<string> |  |
| `readOnly` | boolean |  |
| `translatableKey` | string |  |

## Native endpoint

Through the native MoreApp API, this operation is `GET /api/v2/customers/{{customerId}}/roles/{{roleId}}` (base URL `https://api.moreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-role.md) for the provider-specific parameters and requirements.

