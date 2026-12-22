# Revi.io Reviews: Hello World

Tests the Revi.io Reviews API connection.

```
POST https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/hello-world/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revi.io Reviews `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/hello-world/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "test": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/hello-world/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "test": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `test` | string | yes | A test string echoed back by Revi's hello_world endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | Echoed test message returned by Revi. |
| `success` | boolean | Whether the hello_world request succeeded. |

## Native endpoint

Through the native Revi.io Reviews API, this operation is `POST /hello_world` (base URL `https://api.revi.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/hello-world.md) for the provider-specific parameters and requirements.

