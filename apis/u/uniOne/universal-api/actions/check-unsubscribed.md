# UniOne: Check Unsubscribed

Checks whether an email address is unsubscribed in UniOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/check-unsubscribed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UniOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/check-unsubscribed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "user@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/check-unsubscribed/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "user@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | yes | Email address to check in the unsubscribed list. Example: `user@example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "is_unsubscribed": true,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `is_unsubscribed` | boolean |  |
| `status` | string |  |

## Native endpoint

Through the native UniOne API, this operation is `POST unsubscribed/check.json` (base URL `https://api.unione.io/en/transactional/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-unsubscribed.md) for the provider-specific parameters and requirements.

