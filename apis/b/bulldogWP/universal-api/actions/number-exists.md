# Bulldog-WP: Check number exists

Checks whether phone numbers exist in Bulldog-WP.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/number-exists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bulldog-WP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/number-exists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/number-exists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `phone` | string | yes | Phone number to check for WhatsApp availability. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "businessInfo": {},
      "country": {},
      "exists": true,
      "isBusiness": true,
      "link": "https://example.com",
      "phone": "string",
      "wid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessInfo` | object |  |
| `country` | object |  |
| `exists` | boolean |  |
| `isBusiness` | boolean |  |
| `link` | string |  |
| `phone` | string |  |
| `wid` | string |  |

## Native endpoint

Through the native Bulldog-WP API, this operation is `POST /numbers/exists` (base URL `https://api.bulldog-wp.co.il/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/number-exists.md) for the provider-specific parameters and requirements.

