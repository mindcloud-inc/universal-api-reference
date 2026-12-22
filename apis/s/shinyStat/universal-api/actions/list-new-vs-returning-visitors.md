# ShinyStat: List New Vs Returning Visitors

Retrieves new versus returning visitor metrics from ShinyStat.

```
POST https://connect.mindcloud.co/v2/universal/apps/shinyStat/actions/list-new-vs-returning-visitors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShinyStat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shinyStat/actions/list-new-vs-returning-visitors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "href": "/"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shinyStat/actions/list-new-vs-returning-visitors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "href": "/"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `href` | string | yes | Temporary default route for this report. Replace with the exact internal ShinyStat report route once authenticated dashboard evidence is available. Default: `/`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ShinyStat API returns.

## Native endpoint

Through the native ShinyStat API, this operation is `POST /ajax` (base URL `https://report.shinystat.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-new-vs-returning-visitors.md) for the provider-specific parameters and requirements.

