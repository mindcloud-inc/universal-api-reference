# Splitwise: List Supported Currencies

Retrieves supported currencies from Splitwise.

```
POST https://connect.mindcloud.co/v2/universal/apps/splitwise/actions/list-supported-currencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Splitwise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/splitwise/actions/list-supported-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/splitwise/actions/list-supported-currencies/run', {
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
      "currencies": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currencies` | array<object> | Supported currencies returned by Splitwise. |

## Native endpoint

Through the native Splitwise API, this operation is `GET /get_currencies` (base URL `https://secure.splitwise.com/api/v3.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supported-currencies.md) for the provider-specific parameters and requirements.

