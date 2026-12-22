# Edoobox: Get Category Dashboard

Retrieves a category dashboard from Edoobox.

```
POST https://connect.mindcloud.co/v2/universal/apps/edoobox/actions/get-category-dashboard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Edoobox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edoobox/actions/get-category-dashboard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categoryId": "category_89bc96e49be5_7511246288"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edoobox/actions/get-category-dashboard/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categoryId": "category_89bc96e49be5_7511246288"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryId` | string | yes | The edoobox category ID. Default: `category_89bc96e49be5_7511246288`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": true,
      "categoryId": "string",
      "categoryStats": {
        "chartLine": {
          "bookings": {
            "created": {
              "columns": [
                {
                  "field": "string",
                  "type": "string"
                }
              ]
            },
            "started": {
              "columns": [
                {
                  "field": "string",
                  "type": "string"
                }
              ]
            },
            "waitingList": {
              "columns": [
                {
                  "field": "string",
                  "type": "string"
                }
              ]
            }
          },
          "vouchers": {
            "columns": [
              {
                "field": "string",
                "type": "string"
              }
            ]
          }
        },
        "countBooking": 1,
        "countOffer": 1
      },
      "promotions": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | boolean |  |
| `categoryId` | string |  |
| `categoryStats.chartLine.bookings.created.columns[].field` | string |  |
| `categoryStats.chartLine.bookings.created.columns[].type` | string |  |
| `categoryStats.chartLine.bookings.started.columns[].field` | string |  |
| `categoryStats.chartLine.bookings.started.columns[].type` | string |  |
| `categoryStats.chartLine.bookings.waitingList.columns[].field` | string |  |
| `categoryStats.chartLine.bookings.waitingList.columns[].type` | string |  |
| `categoryStats.chartLine.vouchers.columns[].field` | string |  |
| `categoryStats.chartLine.vouchers.columns[].type` | string |  |
| `categoryStats.countBooking` | number |  |
| `categoryStats.countOffer` | number |  |
| `promotions` | boolean |  |

## Native endpoint

Through the native Edoobox API, this operation is `GET /category/:category_id/dashboard` (base URL `https://app2.edoobox.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-category-dashboard.md) for the provider-specific parameters and requirements.

