# EARLY: List Time Entries in Range

Retrieves time entries from EARLY in a date range.

```
POST https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/list-time-entries-in-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EARLY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/list-time-entries-in-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "start": "string",
    "end": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/list-time-entries-in-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "start": "string",
      "end": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | string | yes | Range start timestamp in EARLY format, for example 2016-01-01T00:00:00.000. |
| `end` | string | yes | Range end timestamp in EARLY format, for example 2017-12-31T23:59:59.999. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EARLY API returns.

## Native endpoint

Through the native EARLY API, this operation is `GET /api/v4/time-entries/:start/:end` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-time-entries-in-range.md) for the provider-specific parameters and requirements.

