# SignRequest: Cancel SignRequest



```
POST https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/cancel-sign-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignRequest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/cancel-sign-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "38525278-876a-4f53-a69c-db39e82c753f"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/cancel-sign-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "38525278-876a-4f53-a69c-db39e82c753f"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | UUID of the SignRequest to cancel Example: `38525278-876a-4f53-a69c-db39e82c753f`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cancelled": true,
      "detail": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelled` | boolean |  |
| `detail` | string |  |

## Native endpoint

Through the native SignRequest API, this operation is `POST /signrequests/:uuid/cancel_signrequest/` (base URL `https://signrequest.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-sign-request.md) for the provider-specific parameters and requirements.

