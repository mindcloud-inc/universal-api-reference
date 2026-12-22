# Greip - Fraud Prevention: Get BIN/IIN Lookup

Retrieves BIN/IIN lookup data from Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-bin-iin-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-bin-iin-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bin": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-bin-iin-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bin": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bin` | string | yes | The card BIN or IIN to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bin": "string",
      "blacklisted": true,
      "info": {},
      "isValid": true,
      "reason": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bin` | string |  |
| `blacklisted` | boolean |  |
| `info` | object |  |
| `isValid` | boolean |  |
| `reason` | string |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `GET /lookup/bin` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bin-iin-lookup.md) for the provider-specific parameters and requirements.

