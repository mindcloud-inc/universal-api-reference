# InsightIQ: Get Async Creator Profile Analytics

Retrieves an async creator analytics result from InsightIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-async-creator-profile-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InsightIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-async-creator-profile-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-async-creator-profile-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | InsightIQ job ID for the async profile analytics request |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": {},
      "id": "string",
      "is_part_of_creator_list": true,
      "price_explanations": [
        {}
      ],
      "pricing": {},
      "profile": {},
      "status": "string",
      "work_platform": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | object |  |
| `id` | string |  |
| `is_part_of_creator_list` | boolean |  |
| `price_explanations` | array<object> |  |
| `pricing` | object |  |
| `profile` | object |  |
| `status` | string |  |
| `work_platform` | object |  |

## Native endpoint

Through the native InsightIQ API, this operation is `GET /v1/social/creators/async/profiles/analytics/:id` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-async-creator-profile-analytics.md) for the provider-specific parameters and requirements.

