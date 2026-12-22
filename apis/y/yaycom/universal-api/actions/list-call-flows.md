# Yay.com: List Call Flows

Retrieves call flows from Yay.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/yaycom/actions/list-call-flows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yay.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yaycom/actions/list-call-flows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yaycom/actions/list-call-flows/run', {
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
      "extension": 1,
      "flow": {},
      "name": "Ava Chen",
      "showCallRouteName": true,
      "showOriginalCallerId": true,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `extension` | number |  |
| `flow` | object |  |
| `name` | string |  |
| `showCallRouteName` | boolean |  |
| `showOriginalCallerId` | boolean |  |
| `uuid` | string |  |

## Native endpoint

Through the native Yay.com API, this operation is `GET /voip/flow` (base URL `https://api.yay.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-call-flows.md) for the provider-specific parameters and requirements.

