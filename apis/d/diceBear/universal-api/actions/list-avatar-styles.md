# DiceBear: List Avatar Styles



```
POST https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/list-avatar-styles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DiceBear `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/list-avatar-styles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/list-avatar-styles/run', {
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
      "styles": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `styles` | array<string> | Style names currently available in DiceBear 10.x. |

## Native endpoint

Through the native DiceBear API, this operation is `GET /` (base URL `https://api.dicebear.com/10.x`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-avatar-styles.md) for the provider-specific parameters and requirements.

