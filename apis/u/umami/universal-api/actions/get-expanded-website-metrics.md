# Umami: Get Expanded Website Metrics



```
POST https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-expanded-website-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Umami `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-expanded-website-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string",
    "startAt": 1,
    "endAt": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-expanded-website-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string",
      "startAt": 1,
      "endAt": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `websiteId` | string | yes | The website ID. |
| `startAt` | number | yes | Start timestamp in milliseconds. |
| `endAt` | number | yes | End timestamp in milliseconds. |
| `type` | string | no | Metric type to group by. One of: `0`, `1`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bounces": 1,
      "name": "Ava Chen",
      "pageviews": 1,
      "totaltime": 1,
      "visitors": 1,
      "visits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounces` | number | Bounce count. |
| `name` | string | Metric bucket name. |
| `pageviews` | number | Pageview count. |
| `totaltime` | number | Total time spent. |
| `visitors` | number | Unique visitor count. |
| `visits` | number | Visit count. |

## Native endpoint

Through the native Umami API, this operation is `GET /websites/:websiteId/metrics/expanded` (base URL `https://api.umami.is/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-expanded-website-metrics.md) for the provider-specific parameters and requirements.

