# Fluents: List Available Numbers

Retrieves available phone numbers from Fluents.

```
POST https://connect.mindcloud.co/v2/universal/apps/fluents/actions/list-available-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fluents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fluents/actions/list-available-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "limit": 1,
    "telephonyProvider": "string",
    "telephonyAccountConnection": "string",
    "filters": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fluents/actions/list-available-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "limit": 1,
      "telephonyProvider": "string",
      "telephonyAccountConnection": "string",
      "filters": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | yes | Maximum number of available numbers to return. |
| `telephonyProvider` | string | yes | Telephony provider to search, for example twilio. |
| `telephonyAccountConnection` | string | yes | Fluents telephony account connection ID to source numbers from. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | string | yes | JSON-encoded Fluents filters string. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "has_more": true,
      "items": [
        {}
      ],
      "page": 1,
      "size": 1,
      "total": 1,
      "total_is_estimated": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `has_more` | boolean |  |
| `items` | array<object> |  |
| `page` | number |  |
| `size` | number |  |
| `total` | number |  |
| `total_is_estimated` | boolean |  |

## Native endpoint

Through the native Fluents API, this operation is `GET /numbers/available` (base URL `https://api.fluents.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-numbers.md) for the provider-specific parameters and requirements.

