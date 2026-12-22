# Bokun: Get Pricing Category

Retrieves a pricing category by ID from Bokun.

```
POST https://connect.mindcloud.co/v2/universal/apps/bokun/actions/get-pricing-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bokun `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bokun/actions/get-pricing-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pricingCategoryId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bokun/actions/get-pricing-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pricingCategoryId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pricingCategoryId` | number | yes | The Bokun pricing category ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ageQualified": true,
      "dependent": true,
      "groupSize": 1,
      "id": 1,
      "internalUseOnly": true,
      "masterCategoryId": 1,
      "maxAge": 1,
      "maxDependentSum": 1,
      "maxPerMaster": 1,
      "minAge": 1,
      "occupancy": 1,
      "sumDependentCategories": true,
      "ticketCategory": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ageQualified` | boolean |  |
| `dependent` | boolean |  |
| `groupSize` | number |  |
| `id` | number |  |
| `internalUseOnly` | boolean |  |
| `masterCategoryId` | number |  |
| `maxAge` | number |  |
| `maxDependentSum` | number |  |
| `maxPerMaster` | number |  |
| `minAge` | number |  |
| `occupancy` | number |  |
| `sumDependentCategories` | boolean |  |
| `ticketCategory` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Bokun API, this operation is `GET /restapi/v2.0/pricing/category/:pricingCategoryId` (base URL `https://api.bokun.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pricing-category.md) for the provider-specific parameters and requirements.

