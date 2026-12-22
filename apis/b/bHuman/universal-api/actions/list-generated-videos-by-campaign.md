# BHuman: List Generated Videos by Campaign

Retrieves generated videos for a campaign in BHuman.

```
POST https://connect.mindcloud.co/v2/universal/apps/bHuman/actions/list-generated-videos-by-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BHuman `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bHuman/actions/list-generated-videos-by-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bHuman/actions/list-generated-videos-by-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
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
| `campaignId` | string | yes | The campaign ID to look up generated videos for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "result": {
        "total": 1,
        "videos": [
          "string"
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `result.total` | number |  |
| `result.videos` | array |  |

## Native endpoint

Through the native BHuman API, this operation is `GET /ai_studio/generated_video_by_campaign_id` (base URL `https://studio.bhuman.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-generated-videos-by-campaign.md) for the provider-specific parameters and requirements.

