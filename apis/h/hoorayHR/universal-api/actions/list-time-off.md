# HoorayHR: List Time Off

Retrieves time off records from HoorayHR.

```
POST https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/list-time-off/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoorayHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/list-time-off/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/list-time-off/run', {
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
| `timeOffType` | string | no | Optional filter for a specific time off type. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native HoorayHR API returns.

## Native endpoint

Through the native HoorayHR API, this operation is `GET /time-off` (base URL `https://api.hoorayhr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-time-off.md) for the provider-specific parameters and requirements.

