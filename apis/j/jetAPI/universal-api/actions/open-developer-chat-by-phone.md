# JetAPI: Open Developer Chat By Phone

Retrieves a developer chat link from JetAPI by phone.

```
POST https://connect.mindcloud.co/v2/universal/apps/jetAPI/actions/open-developer-chat-by-phone/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JetAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jetAPI/actions/open-developer-chat-by-phone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1,
    "hash": "string",
    "phone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jetAPI/actions/open-developer-chat-by-phone/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1,
      "hash": "string",
      "phone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | Customer identifier for the developer chat. |
| `hash` | string | yes | Developer chat hash. |
| `phone` | string | yes | Phone number to open in the developer chat. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "html": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `html` | string | Raw HTML content returned by the developer chat page. |

## Native endpoint

Through the native JetAPI API, this operation is `GET /developer_chat` (base URL `https://api.jetapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/open-developer-chat-by-phone.md) for the provider-specific parameters and requirements.

