# TimeRex: Get One Time URL

Retrieves a one-time URL from TimeRex.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/get-one-time-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimeRex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/get-one-time-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "oneTimeUrlId": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/get-one-time-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "oneTimeUrlId": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `oneTimeUrlId` | string | yes | The TimeRex one-time URL identifier. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native TimeRex API returns.

## Native endpoint

Through the native TimeRex API, this operation is `GET /calendars/one-time-url/:oneTimeUrlId` (base URL `https://timerex.net/api/beta`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-one-time-url.md) for the provider-specific parameters and requirements.

