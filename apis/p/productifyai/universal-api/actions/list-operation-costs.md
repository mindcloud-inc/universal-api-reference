# Productify.ai: List Operation Costs



```
POST https://connect.mindcloud.co/v2/universal/apps/productifyai/actions/list-operation-costs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productify.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productifyai/actions/list-operation-costs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productifyai/actions/list-operation-costs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "batches": [
        {}
      ],
      "description": "string",
      "heading": "string",
      "modelState": {},
      "translationAdditionalCost": 1,
      "wasSuccessful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batches` | array<object> |  |
| `description` | string |  |
| `heading` | string |  |
| `modelState` | object |  |
| `translationAdditionalCost` | number |  |
| `wasSuccessful` | boolean |  |

## Native endpoint

Through the native Productify.ai API, this operation is `GET /pricing/operation-costs` (base URL `https://api.productify.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-operation-costs.md) for the provider-specific parameters and requirements.

