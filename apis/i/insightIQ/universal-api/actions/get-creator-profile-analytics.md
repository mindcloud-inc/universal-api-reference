# InsightIQ: Get Creator Profile Analytics

Retrieves creator profile analytics from InsightIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-creator-profile-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InsightIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-creator-profile-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string",
    "workPlatformId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-creator-profile-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string",
      "workPlatformId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | URL, username, handle, or profile URL to analyze |
| `isPremium` | boolean | no | Premium analytics mode for Twitch only |
| `metricCalculationMethod` | string | no | Metric aggregation method; supports average or median Default: `average`. |
| `workPlatformId` | string | yes | Work platform ID for the profile lookup |

## Response

```json
{
  "success": true,
  "data": [
    {
      "is_part_of_creator_list": true,
      "price_explanations": [
        {}
      ],
      "pricing": {},
      "profile": {},
      "work_platform": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `is_part_of_creator_list` | boolean |  |
| `price_explanations` | array<object> |  |
| `pricing` | object |  |
| `profile` | object |  |
| `work_platform` | object |  |

## Native endpoint

Through the native InsightIQ API, this operation is `POST /v1/social/creators/profiles/analytics` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-creator-profile-analytics.md) for the provider-specific parameters and requirements.

