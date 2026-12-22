# Umami: Get Website Pageviews



```
POST https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-website-pageviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Umami `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-website-pageviews/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/umami/actions/get-website-pageviews/run', {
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
| `startAt` | number | yes | Start timestamp in milliseconds. |
| `endAt` | number | yes | End timestamp in milliseconds. |
| `unit` | string | no | Time bucket unit. One of: `0`, `1`, `2`, `3`. |
| `timezone` | string | no | Timezone like America/Los_Angeles. |
| `compare` | string | no | Comparison period. One of: `0`, `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pageviews": [
        {}
      ],
      "sessions": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pageviews` | array<object> | Time-series pageview points. |
| `sessions` | array<object> | Time-series session points. |

## Native endpoint

Through the native Umami API, this operation is `GET /websites/:websiteId/pageviews` (base URL `https://api.umami.is/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-website-pageviews.md) for the provider-specific parameters and requirements.

