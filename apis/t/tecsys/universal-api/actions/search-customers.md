# Tecsys: Search Customers



```
POST https://connect.mindcloud.co/v2/universal/apps/tecsys/actions/search-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tecsys `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tecsys/actions/search-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customer": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tecsys/actions/search-customers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customer": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customer` | string | yes | Tecsys customer number to look up. |
| `maxRows` | number | no | Maximum number of matching customer records to return. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Chargeto": "string",
      "Customer": "string",
      "Name": "Ava Chen",
      "OrganizationGroup": "string",
      "PrepaidOrCollect": "string",
      "SalesRepresentative": "string",
      "ShippingPriority": "string",
      "Status": "string",
      "Term": "string",
      "Warehouse": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Chargeto` | string | Billing / charge-to customer number |
| `Customer` | string | Tecsys customer number |
| `Name` | string | Customer name |
| `OrganizationGroup` | string | Customer organization group |
| `PrepaidOrCollect` | string | Customer freight billing default |
| `SalesRepresentative` | string | Customer sales representative |
| `ShippingPriority` | string | Customer shipping priority |
| `Status` | string | Customer status |
| `Term` | string | Payment term |
| `Warehouse` | string | Customer default warehouse |

## Native endpoint

Through the native Tecsys API, this operation is `POST /itopia/ws/DmsWebService` (base URL `https://prosol-test.npr.app.tecsys.cloud:443`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-customers.md) for the provider-specific parameters and requirements.

