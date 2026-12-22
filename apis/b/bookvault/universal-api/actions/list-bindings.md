# Bookvault: List Bindings

Retrieves available bindings from Bookvault.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-bindings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookvault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-bindings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-bindings/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "BindID": 1,
      "Binding": "string",
      "International": {},
      "MaxSpineWidth": 1,
      "Messages": [
        "string"
      ],
      "MinHeight": 1,
      "MinWidth": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BindID` | number |  |
| `Binding` | string |  |
| `International` | object |  |
| `MaxSpineWidth` | number |  |
| `Messages` | array<string> |  |
| `MinHeight` | number |  |
| `MinWidth` | number |  |

## Native endpoint

Through the native Bookvault API, this operation is `GET /Bindings` (base URL `https://api.bookvault.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bindings.md) for the provider-specific parameters and requirements.

