# Ahrefs: Get Backlinks Stats



```
POST https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/get-backlinks-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ahrefs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/get-backlinks-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "string",
    "date": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/get-backlinks-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "string",
      "date": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mode` | string | no | Target scope: exact, prefix, domain, or subdomains. |
| `target` | string | yes | Domain or URL to analyze. |
| `date` | date | yes | Report date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allTime": 1,
      "allTimeRefdomains": 1,
      "live": 1,
      "liveRefdomains": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allTime` | number | Total number of backlinks pointing to the target, all time. |
| `allTimeRefdomains` | number | Total number of referring domains linking to the target, all time. |
| `live` | number | Number of live backlinks pointing to the target. |
| `liveRefdomains` | number | Number of live referring domains linking to the target. |

## Native endpoint

Through the native Ahrefs API, this operation is `GET /site-explorer/backlinks-stats` (base URL `https://api.ahrefs.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-backlinks-stats.md) for the provider-specific parameters and requirements.

