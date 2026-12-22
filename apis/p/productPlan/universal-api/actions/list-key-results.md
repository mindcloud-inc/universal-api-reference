# ProductPlan: List Key Results

Lists key results for an objective in ProductPlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/list-key-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProductPlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/list-key-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectiveId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/list-key-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectiveId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectiveId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "paging": {},
      "results": [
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
| `paging` | object | Pagination metadata for the response. |
| `results` | array<object> | Collection of records returned by this ProductPlan list endpoint. |

## Native endpoint

Through the native ProductPlan API, this operation is `GET /strategy/objectives/:objective_id/key_results` (base URL `https://app.productplan.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-key-results.md) for the provider-specific parameters and requirements.

