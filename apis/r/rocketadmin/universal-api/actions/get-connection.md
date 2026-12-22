# Rocketadmin: Get Connection



```
POST https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/get-connection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rocketadmin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/get-connection/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/get-connection/run', {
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
      "accessLevel": "string",
      "connection": {
        "database": "string",
        "host": "string",
        "id": "string",
        "port": 1,
        "title": "string",
        "type": "string",
        "username": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessLevel` | string |  |
| `connection` | object |  |
| `connection.database` | string |  |
| `connection.host` | string |  |
| `connection.id` | string |  |
| `connection.port` | number |  |
| `connection.title` | string |  |
| `connection.type` | string |  |
| `connection.username` | string |  |

## Native endpoint

Through the native Rocketadmin API, this operation is `GET /connection/one/:connectionId` (base URL `https://app.rocketadmin.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-connection.md) for the provider-specific parameters and requirements.

