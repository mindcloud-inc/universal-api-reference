# JVZoo: Retrieve Affiliate Status

Retrieves affiliate status for a JVZoo product.

```
POST https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/retrieve-affiliate-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JVZoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/retrieve-affiliate-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "affiliateId": 1,
    "productId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/retrieve-affiliate-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "affiliateId": 1,
      "productId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `affiliateId` | number | yes | The ID of the affiliate. |
| `productId` | number | yes | The ID of the product. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliateId": "string",
      "comments": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "customCommission": "string",
      "delayedCommission": "string",
      "productId": 1,
      "statusId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliateId` | string | Affiliate ID. |
| `comments` | string | Relationship comments. |
| `created` | date | When the affiliate relationship was created. |
| `customCommission` | string | Custom commission rate. |
| `delayedCommission` | string | Delayed commission value. |
| `productId` | number | Product ID. |
| `statusId` | number | Affiliate status ID. |

## Native endpoint

Through the native JVZoo API, this operation is `GET /products/:product_id/affiliates/:affiliate_id` (base URL `https://api.jvzoo.com/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-affiliate-status.md) for the provider-specific parameters and requirements.

