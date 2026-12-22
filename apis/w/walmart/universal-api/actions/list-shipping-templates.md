# Walmart: List Shipping Templates

Get all the shipping templates for a Seller.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-shipping-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-shipping-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-shipping-templates/run', {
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
      "createdDate": 1,
      "id": "string",
      "modifiedDate": 1,
      "name": "Ava Chen",
      "rateModelType": "string",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdDate` | number |  |
| `id` | string |  |
| `modifiedDate` | number |  |
| `name` | string |  |
| `rateModelType` | string |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/settings/shipping/templates` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-shipping-templates.md) for the provider-specific parameters and requirements.

