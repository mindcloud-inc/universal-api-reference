# Key Value Storage: List Keys

Returns one row per key stored in a namespace, ordered by key. Values are not included; read them with Get Value.

```
POST https://connect.mindcloud.co/v2/universal/apps/keyValueStorage/actions/list-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Key Value Storage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyValueStorage/actions/list-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "namespace": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keyValueStorage/actions/list-keys/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "namespace": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `namespace` | list | yes |  |
| `limit` | number | no | Maximum keys to return. Defaults to 1000, capped at 5000. |
| `offset` | number | no | Number of keys to skip. Combine with Limit to page through a large namespace. |
| `createdOnFrom` | date | no |  |
| `createdOnTo` | date | no |  |
| `updatedOnFrom` | date | no |  |
| `updatedOnTo` | date | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": "string",
      "key": "string",
      "namespace": "Ava Chen",
      "updatedOn": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | string |  |
| `key` | string |  |
| `namespace` | string |  |
| `updatedOn` | string |  |

## Native endpoint

Through the native Key Value Storage API, this operation is `GET`. The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-keys.md) for the provider-specific parameters and requirements.

