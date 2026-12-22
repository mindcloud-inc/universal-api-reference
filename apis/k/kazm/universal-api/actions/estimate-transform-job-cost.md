# Kazm: Estimate Transform Job Cost

Retrieves a transform job cost estimate from Kazm.

```
POST https://connect.mindcloud.co/v2/universal/apps/kazm/actions/estimate-transform-job-cost/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kazm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kazm/actions/estimate-transform-job-cost/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "config": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kazm/actions/estimate-transform-job-cost/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "config": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | object | yes | Transform job configuration payload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "steps": [
        {}
      ],
      "total_cost_dollars": 1,
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `steps` | array<object> |  |
| `total_cost_dollars` | number |  |
| `usage` | object |  |

## Native endpoint

Through the native Kazm API, this operation is `POST /transform-jobs/cost-estimation` (base URL `https://api.lightningrod.ai/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/estimate-transform-job-cost.md) for the provider-specific parameters and requirements.

