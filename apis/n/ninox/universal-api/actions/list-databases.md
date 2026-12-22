# Ninox: List Databases

Retrieves multiple databases from Ninox.

```
POST https://connect.mindcloud.co/v2/universal/apps/ninox/actions/list-databases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ninox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninox/actions/list-databases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "YcHTn3ir8XNSp5EXK"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ninox/actions/list-databases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "YcHTn3ir8XNSp5EXK"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | Workspace ID that owns the databases. Example: `YcHTn3ir8XNSp5EXK`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Database ID. |
| `name` | string | Database name. |

## Native endpoint

Through the native Ninox API, this operation is `GET teams/:teamid/databases` (base URL `https://api.ninox.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-databases.md) for the provider-specific parameters and requirements.

