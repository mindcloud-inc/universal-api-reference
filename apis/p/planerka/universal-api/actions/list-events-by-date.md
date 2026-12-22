# Planerka: List events by date

Retrieves events from Planerka for a specific date.

```
POST https://connect.mindcloud.co/v2/universal/apps/planerka/actions/list-events-by-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planerka `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planerka/actions/list-events-by-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planerka/actions/list-events-by-date/run', {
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
| `date` | string | no | Date in d.m.Y format used to list events for a single day. Example: `21.04.2026`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Planerka API returns.

## Native endpoint

Through the native Planerka API, this operation is `GET /event/` (base URL `https://planerka.app/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-events-by-date.md) for the provider-specific parameters and requirements.

