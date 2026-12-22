# jo4.io: Get A/B Test Stats



```
POST https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/get-ab-test-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a jo4.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/get-ab-test-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "de80effb9e48402a83afc77f947f82e4"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/get-ab-test-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "de80effb9e48402a83afc77f947f82e4"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | Default: `de80effb9e48402a83afc77f947f82e4`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bestVariantId": 1,
      "bestVariantName": "Ava Chen",
      "endedAt": 1,
      "hasStatisticalSignificance": true,
      "minVisitorsRequired": 1,
      "slug": "string",
      "startedAt": 1,
      "status": "string",
      "totalConversions": 1,
      "totalRevenue": 1,
      "totalVisitors": 1,
      "urlId": 1,
      "variants": [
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
| `bestVariantId` | number |  |
| `bestVariantName` | string |  |
| `endedAt` | number |  |
| `hasStatisticalSignificance` | boolean |  |
| `minVisitorsRequired` | number |  |
| `slug` | string |  |
| `startedAt` | number |  |
| `status` | string |  |
| `totalConversions` | number |  |
| `totalRevenue` | number |  |
| `totalVisitors` | number |  |
| `urlId` | number |  |
| `variants` | array<object> |  |

## Native endpoint

Through the native jo4.io API, this operation is `GET /protected/url/:slug/ab-test` (base URL `https://jo4-api.jo4.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ab-test-stats.md) for the provider-specific parameters and requirements.

