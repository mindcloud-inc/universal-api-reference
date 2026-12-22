# Emporix Commerce Engine: Get Price List

Retrieves a price list from Emporix Commerce Engine.

```
POST https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-price-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emporix Commerce Engine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-price-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "priceListId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-price-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "priceListId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `priceListId` | string | yes | The unique ID of the price list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countries": [
        "string"
      ],
      "currency": "string",
      "customerGroups": [
        {}
      ],
      "id": "string",
      "legalEntityId": "string",
      "metadata": {},
      "name": {},
      "regions": [
        "string"
      ],
      "siteCode": "string",
      "validity": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countries` | array<string> |  |
| `currency` | string |  |
| `customerGroups` | array<object> |  |
| `id` | string |  |
| `legalEntityId` | string |  |
| `metadata` | object |  |
| `name` | object |  |
| `regions` | array<string> |  |
| `siteCode` | string |  |
| `validity` | object |  |

## Native endpoint

Through the native Emporix Commerce Engine API, this operation is `GET /price/{{credentials.tenantId}}/price-lists/:priceListId` (base URL `https://api.emporix.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-price-list.md) for the provider-specific parameters and requirements.

