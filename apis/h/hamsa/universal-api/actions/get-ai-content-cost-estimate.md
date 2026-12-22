# Hamsa: Get AI Content Cost Estimate

Retrieves an AI content cost estimate from Hamsa.

```
POST https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-ai-content-cost-estimate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hamsa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-ai-content-cost-estimate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-ai-content-cost-estimate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": 1,
      "error": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | number |  |
| `error` | boolean |  |

## Native endpoint

Through the native Hamsa API, this operation is `GET /v1/jobs/ai-content/estimate` (base URL `https://api.tryhamsa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ai-content-cost-estimate.md) for the provider-specific parameters and requirements.

