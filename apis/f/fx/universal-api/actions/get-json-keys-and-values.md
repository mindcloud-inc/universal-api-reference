# 1001fx: Get JSON Keys and Values

Retrieves JSON object keys and values.

```
POST https://connect.mindcloud.co/v2/universal/apps/fx/actions/get-json-keys-and-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1001fx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fx/actions/get-json-keys-and-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fx/actions/get-json-keys-and-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `json` | object | no | JSON object to inspect. |
| `jsonString` | string | no | JSON string to inspect when not passing a JSON object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {
        "keys": [
          "string"
        ],
        "values": [
          "string"
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result.keys` | array<string> |  |
| `result.values` | array |  |

## Native endpoint

Through the native 1001fx API, this operation is `POST /data/getjsonkeysandvalues` (base URL `https://api.1001fx.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-json-keys-and-values.md) for the provider-specific parameters and requirements.

