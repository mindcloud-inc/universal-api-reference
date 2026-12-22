# Postpone: Get Aggregate Post Metrics

Retrieves aggregate post metrics from Postpone.

```
POST https://connect.mindcloud.co/v2/universal/apps/postpone/actions/get-aggregate-post-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postpone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postpone/actions/get-aggregate-post-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.startDate": "string",
    "variables.endDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postpone/actions/get-aggregate-post-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.startDate": "string",
      "variables.endDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.startDate` | string | yes |  |
| `variables.endDate` | string | yes |  |
| `variables.socialAccountIds[]` | array<string> | no |  |
| `variables.metrics[]` | array<string> | no |  |
| `variables.subreddits[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "metrics": [
        {
          "aggregation": "string",
          "metric": "string",
          "value": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metrics[].aggregation` | string |  |
| `metrics[].metric` | string |  |
| `metrics[].value` | number |  |

## Native endpoint

Through the native Postpone API, this operation is `POST /gql` (base URL `https://api.postpone.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-aggregate-post-metrics.md) for the provider-specific parameters and requirements.

