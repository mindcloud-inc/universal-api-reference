# Umami: Get Realtime



```
POST https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-realtime/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Umami `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-realtime/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-realtime/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "countries": {},
      "events": [
        {}
      ],
      "referrers": {},
      "series": {},
      "timestamp": 1,
      "totals": {},
      "urls": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countries` | object | Realtime visitor counts by country. |
| `events` | array<object> | Recent realtime event rows. |
| `referrers` | object | Realtime visitor counts by referrer. |
| `series` | object | Realtime views and visitors series. |
| `timestamp` | number | Realtime snapshot timestamp in milliseconds. |
| `totals` | object | Realtime aggregate totals. |
| `urls` | object | Realtime visitor counts by URL. |

## Native endpoint

Through the native Umami API, this operation is `GET /realtime/:websiteId` (base URL `https://api.umami.is/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-realtime.md) for the provider-specific parameters and requirements.

