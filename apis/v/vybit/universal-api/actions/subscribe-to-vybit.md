# Vybit: Subscribe to Vybit



```
POST https://connect.mindcloud.co/v2/universal/apps/vybit/actions/subscribe-to-vybit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vybit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vybit/actions/subscribe-to-vybit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vybit/actions/subscribe-to-vybit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | no | The subscription key for the public vybit. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "followingKey": "string",
      "message": "string",
      "result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `followingKey` | string |  |
| `message` | string |  |
| `result` | number |  |

## Native endpoint

Through the native Vybit API, this operation is `POST /subscription/{{key}}` (base URL `https://api.vybit.net/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/subscribe-to-vybit.md) for the provider-specific parameters and requirements.

