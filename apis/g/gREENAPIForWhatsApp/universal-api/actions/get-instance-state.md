# GREEN-API for WhatsApp: Get Instance State

Retrieves the WhatsApp instance state from GREEN-API.

```
POST https://connect.mindcloud.co/v2/universal/apps/gREENAPIForWhatsApp/actions/get-instance-state/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GREEN-API for WhatsApp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gREENAPIForWhatsApp/actions/get-instance-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gREENAPIForWhatsApp/actions/get-instance-state/run', {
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
      "stateInstance": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `stateInstance` | string | Instance state returned by GREEN-API. |

## Native endpoint

Through the native GREEN-API for WhatsApp API, this operation is `GET getStateInstance/:apiTokenInstance` (base URL `{{credentials.apiUrl}}/waInstance{{credentials.idInstance}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-instance-state.md) for the provider-specific parameters and requirements.

