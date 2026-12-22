# Interzoid: Get Full Name And Address Match Similarity Key



```
POST https://connect.mindcloud.co/v2/universal/apps/interzoid/actions/get-full-name-and-address-match-similarity-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Interzoid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/interzoid/actions/get-full-name-and-address-match-similarity-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string",
    "fullname": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/interzoid/actions/get-full-name-and-address-match-similarity-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "string",
      "fullname": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | yes | Street address to encode. |
| `fullname` | string | yes | Full name to encode. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Code": "string",
      "Credits": "string",
      "SimKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Code` | string |  |
| `Credits` | string |  |
| `SimKey` | string |  |

## Native endpoint

Through the native Interzoid API, this operation is `GET /getaddressandfullnamematch` (base URL `https://api.interzoid.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-full-name-and-address-match-similarity-key.md) for the provider-specific parameters and requirements.

