# Rulebricks: Update or Add Dynamic Values

Updates or adds dynamic values in Rulebricks.

```
POST https://connect.mindcloud.co/v2/universal/apps/rulebricks/actions/update-or-add-dynamic-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rulebricks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rulebricks/actions/update-or-add-dynamic-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "values": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rulebricks/actions/update-or-add-dynamic-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "values": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `user_groups[]` | array<string> | no | Optional array of user group names or IDs |
| `values` | object | yes | Dictionary of keys and values to update or add |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Value ID |
| `name` | string | Value name |
| `type` | string | Stored value type |

## Native endpoint

Through the native Rulebricks API, this operation is `POST /values` (base URL `https://rulebricks.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-or-add-dynamic-values.md) for the provider-specific parameters and requirements.

