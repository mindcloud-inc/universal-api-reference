# Mocean API: Request Async Number Lookup



```
POST https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/request-async-number-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mocean API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/request-async-number-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/request-async-number-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callbackUrl` | string | no | Webhook URL for the asynchronous lookup result. |
| `phoneNumber` | string | yes | The phone number to look up, including country code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentCarrier": {},
      "errMsg": "string",
      "msgid": "string",
      "originalCarrier": {},
      "ported": "string",
      "status": 1,
      "to": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentCarrier` | object |  |
| `errMsg` | string |  |
| `msgid` | string |  |
| `originalCarrier` | object |  |
| `ported` | string |  |
| `status` | number |  |
| `to` | string |  |

## Native endpoint

Through the native Mocean API API, this operation is `POST /rest/2/nl?mocean-resp-format=json` (base URL `https://rest.moceanapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/request-async-number-lookup.md) for the provider-specific parameters and requirements.

