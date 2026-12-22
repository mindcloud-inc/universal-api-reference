# White Swan: List Earnings Events

Retrieves earnings events from White Swan.

```
POST https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/list-earnings-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a White Swan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/list-earnings-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/list-earnings-events/run', {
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
| `clientEmail` | string | no | Optionally filter earnings events by client email. |
| `userEmail` | string | no | Optionally filter earnings events by account user email. |
| `lookback` | number | no | Optionally limit events to the last N days. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native White Swan API returns.

## Native endpoint

Through the native White Swan API, this operation is `POST /earnings_event` (base URL `https://app.whiteswan.io/api/1.1/wf`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-earnings-events.md) for the provider-specific parameters and requirements.

