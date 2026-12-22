# Bolna: Search Phone Numbers

Finds available phone numbers by region, locality, or pattern.

```
POST https://connect.mindcloud.co/v2/universal/apps/bolna/actions/search-phone-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bolna `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bolna/actions/search-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bolna/actions/search-phone-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | yes | Country code for the phone-number search, such as US or IN. |
| `pattern` | string | no | Three-character prefix to search against the phone number. |
| `provider` | string | no | Telephony provider filter for the search result. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "friendlyName": "Ava Chen",
      "locality": "string",
      "phoneNumber": "string",
      "price": 1,
      "provider": "string",
      "region": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `friendlyName` | string |  |
| `locality` | string |  |
| `phoneNumber` | string |  |
| `price` | number |  |
| `provider` | string |  |
| `region` | string |  |

## Native endpoint

Through the native Bolna API, this operation is `GET /phone-numbers/search` (base URL `https://api.bolna.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-phone-numbers.md) for the provider-specific parameters and requirements.

