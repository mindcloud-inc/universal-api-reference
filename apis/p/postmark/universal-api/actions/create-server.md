# Postmark: Create Server

Creates a server in Postmark.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmark/actions/create-server/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/create-server/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmark/actions/create-server/run', {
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
      "Color": "string",
      "DeliveryType": "string",
      "ID": 1,
      "InboundAddress": "string",
      "Name": "Ava Chen",
      "ServerLink": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Color` | string |  |
| `DeliveryType` | string |  |
| `ID` | number |  |
| `InboundAddress` | string |  |
| `Name` | string |  |
| `ServerLink` | string |  |

## Native endpoint

Through the native Postmark API, this operation is `POST /servers` (base URL `https://api.postmarkapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-server.md) for the provider-specific parameters and requirements.

