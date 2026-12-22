# GatewayAPI SMS: Check Keyword Availability

Checks whether a keyword is available in GatewayAPI SMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/gatewayAPISMS/actions/check-keyword-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GatewayAPI SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gatewayAPISMS/actions/check-keyword-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shortcode": 1,
    "keyword": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gatewayAPISMS/actions/check-keyword-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shortcode": 1,
      "keyword": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shortcode` | number | yes | Shortcode to check the keyword against. |
| `keyword` | string | yes | Keyword to search for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | boolean |  |

## Native endpoint

Through the native GatewayAPI SMS API, this operation is `POST /api/vas/check` (base URL `https://gatewayapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-keyword-availability.md) for the provider-specific parameters and requirements.

