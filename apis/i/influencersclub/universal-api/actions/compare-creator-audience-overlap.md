# Influencers.club: Compare Creator Audience Overlap

Retrieves audience overlap metrics for multiple creators in Influencers.club.

```
POST https://connect.mindcloud.co/v2/universal/apps/influencersclub/actions/compare-creator-audience-overlap/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Influencers.club `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/influencersclub/actions/compare-creator-audience-overlap/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "platform": "string",
    "creators[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/influencersclub/actions/compare-creator-audience-overlap/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "platform": "string",
      "creators[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `platform` | string | yes | Platform to compare (instagram, tiktok, youtube). |
| `creators[]` | array<string> | yes | Array of 2-10 creator usernames or profile URLs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "basics": {},
      "credits_cost": 1,
      "credits_left": 1,
      "details": [
        {}
      ],
      "status": true,
      "success": true,
      "trial_searches_left": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `basics` | object | Aggregate overlap summary values. |
| `credits_cost` | number | Credits consumed by this request. |
| `credits_left` | number | Remaining account credits after this request. |
| `details` | array<object> | Per-creator audience overlap details. |
| `status` | boolean | Provider status flag for overlap computation. |
| `success` | boolean | Provider success indicator. |
| `trial_searches_left` | number | Remaining trial searches available. |

## Native endpoint

Through the native Influencers.club API, this operation is `POST /public/v1/creators/audience/overlap/` (base URL `https://api-dashboard.influencers.club`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-creator-audience-overlap.md) for the provider-specific parameters and requirements.

