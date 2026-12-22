# Evenium: List Hotels

Retrieves hotels from Evenium.

```
POST https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-hotels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evenium `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-hotels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-hotels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | number | yes | The Evenium event ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adminInfo": "string",
      "disabledAccess": true,
      "email": "ava@example.com",
      "fax": "string",
      "group": "string",
      "id": 1,
      "location": {},
      "name": "Ava Chen",
      "parking": true,
      "phone": "string",
      "rooms": [
        {}
      ],
      "smoking": true,
      "stars": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adminInfo` | string | Additional administrative information. |
| `disabledAccess` | boolean | Whether disabled access is available. |
| `email` | string | Hotel email address. |
| `fax` | string | Hotel fax number. |
| `group` | string | Hotel group label. |
| `id` | number | Hotel ID. |
| `location` | object | Hotel location object. |
| `name` | string | Hotel name. |
| `parking` | boolean | Whether parking is available. |
| `phone` | string | Hotel phone number. |
| `rooms` | array<object> | Hotel rooms. |
| `smoking` | boolean | Whether smoking is allowed. |
| `stars` | number | Hotel star rating. |

## Native endpoint

Through the native Evenium API, this operation is `GET /events/:eventId/hotels` (base URL `https://evenium.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-hotels.md) for the provider-specific parameters and requirements.

