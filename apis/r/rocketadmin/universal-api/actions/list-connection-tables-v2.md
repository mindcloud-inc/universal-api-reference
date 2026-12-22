# Rocketadmin: List Connection Tables V2



```
POST https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/list-connection-tables-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rocketadmin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/list-connection-tables-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connectionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/list-connection-tables-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connectionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionId` | string | yes | Rocketadmin connection identifier from the path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "table_categories": [
        {}
      ],
      "tables": [
        {
          "display_name": "Ava Chen",
          "icon": "string",
          "isView": true,
          "permissions": {
            "add": true,
            "delete": true,
            "edit": true,
            "readonly": true,
            "visibility": true
          },
          "table": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `table_categories` | array<object> |  |
| `tables` | array<object> |  |
| `tables[].display_name` | string |  |
| `tables[].icon` | string |  |
| `tables[].isView` | boolean |  |
| `tables[].permissions` | object |  |
| `tables[].permissions.add` | boolean |  |
| `tables[].permissions.delete` | boolean |  |
| `tables[].permissions.edit` | boolean |  |
| `tables[].permissions.readonly` | boolean |  |
| `tables[].permissions.visibility` | boolean |  |
| `tables[].table` | string |  |

## Native endpoint

Through the native Rocketadmin API, this operation is `GET /connection/tables/v2/:connectionId` (base URL `https://app.rocketadmin.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-connection-tables-v2.md) for the provider-specific parameters and requirements.

