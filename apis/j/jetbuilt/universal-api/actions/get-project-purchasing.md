# Jetbuilt: Get Project Purchasing



```
POST https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-project-purchasing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jetbuilt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-project-purchasing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-project-purchasing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lineItems": [
        {
          "cost": "string",
          "fullName": "Ava Chen",
          "ids": [
            1
          ],
          "orderNotes": {},
          "orderQuantity": "string",
          "orderStatus": "string",
          "projectQuantity": "string",
          "shortDescription": "string",
          "soldChangeOrder": true,
          "source": {},
          "totalOrderCost": "string"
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
| `lineItems[].cost` | string |  |
| `lineItems[].fullName` | string |  |
| `lineItems[].ids[]` | number |  |
| `lineItems[].orderNotes` | object |  |
| `lineItems[].orderQuantity` | string |  |
| `lineItems[].orderStatus` | string |  |
| `lineItems[].projectQuantity` | string |  |
| `lineItems[].shortDescription` | string |  |
| `lineItems[].soldChangeOrder` | boolean |  |
| `lineItems[].source` | object |  |
| `lineItems[].totalOrderCost` | string |  |

## Native endpoint

Through the native Jetbuilt API, this operation is `GET projects/[:projectId]/purchasing` (base URL `https://app.jetbuilt.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-purchasing.md) for the provider-specific parameters and requirements.

