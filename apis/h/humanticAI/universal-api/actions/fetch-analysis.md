# Humantic AI: Fetch Analysis



```
POST https://connect.mindcloud.co/v2/universal/apps/humanticAI/actions/fetch-analysis/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Humantic AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/humanticAI/actions/fetch-analysis/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/humanticAI/actions/fetch-analysis/run', {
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
| `id` | string | yes | The same identifier used when the analysis was created. |
| `persona` | string | no | Optional persona context. Humantic documents `sales` and `hiring`; multiple values can be comma-delimited. Accepts multiple values in one string, delimited by `,`. Example: `sales,hiring`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `override` | boolean | no | When true, Humantic may return results for text input under 300 words; docs warn the results may be inaccurate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "metadata": {
        "analysis_status": "string",
        "analysis_type": "string",
        "confidence": {
          "level": "string",
          "score": 1
        },
        "s3_analysis_status": "string",
        "status": "string",
        "status_code": 1
      },
      "results": {
        "persona": {
          "hiring": {
            "profile_url": "https://example.com"
          },
          "sales": {
            "profile_url": "https://example.com"
          }
        },
        "user_id": "string"
      },
      "status": "string",
      "usage_stats": {
        "user_profile": {
          "consumed": 1,
          "limit": 1,
          "remaining": 1,
          "subscription_status": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `metadata.analysis_status` | string |  |
| `metadata.analysis_type` | string |  |
| `metadata.confidence.level` | string |  |
| `metadata.confidence.score` | number |  |
| `metadata.s3_analysis_status` | string |  |
| `metadata.status` | string |  |
| `metadata.status_code` | number |  |
| `results.persona.hiring.profile_url` | string |  |
| `results.persona.sales.profile_url` | string |  |
| `results.user_id` | string |  |
| `status` | string |  |
| `usage_stats.user_profile.consumed` | number |  |
| `usage_stats.user_profile.limit` | number |  |
| `usage_stats.user_profile.remaining` | number |  |
| `usage_stats.user_profile.subscription_status` | string |  |

## Native endpoint

Through the native Humantic AI API, this operation is `GET /user-profile/` (base URL `https://api.humantic.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-analysis.md) for the provider-specific parameters and requirements.

