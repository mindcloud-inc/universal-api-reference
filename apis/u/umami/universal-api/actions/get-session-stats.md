# Umami: Get Session Stats



```
POST https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-session-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Umami `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-session-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string",
    "startAt": 1,
    "endAt": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-session-stats/run', {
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
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `websiteId` | string | yes | The website ID. |
| `startAt` | number | yes | Timestamp in milliseconds for the start of the reporting range. |
| `endAt` | number | yes | Timestamp in milliseconds for the end of the reporting range. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countries": {},
      "events": {},
      "pageviews": {},
      "visitors": {},
      "visits": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countries` | object | Country-count metric summary object. |
| `events` | object | Event-count metric summary object. |
| `pageviews` | object | Pageview metric summary object. |
| `visitors` | object | Visitor metric summary object. |
| `visits` | object | Visit metric summary object. |

## Native endpoint

Through the native Umami API, this operation is `GET /websites/:websiteId/sessions/stats` (base URL `https://api.umami.is/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-session-stats.md) for the provider-specific parameters and requirements.

