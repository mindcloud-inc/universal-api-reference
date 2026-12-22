# Walmart: Get Fulfillment Center Coverages

This API provides the list of all fullfillment centers for the seller and their coverage areas defined by Walmart based on the address.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-fulfillment-center-coverages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-fulfillment-center-coverages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-fulfillment-center-coverages/run', {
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
      "coverageArea": [
        "string"
      ],
      "shipNode": "string",
      "shipNodeName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `coverageArea[]` | string |  |
| `shipNode` | string |  |
| `shipNodeName` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/settings/shipping/shipnodes/coverage` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fulfillment-center-coverages.md) for the provider-specific parameters and requirements.

