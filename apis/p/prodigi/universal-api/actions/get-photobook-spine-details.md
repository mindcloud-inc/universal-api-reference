# Prodigi: Get Photobook Spine Details

Retrieves the required spine width for a Prodigi photobook.

```
POST https://connect.mindcloud.co/v2/universal/apps/prodigi/actions/get-photobook-spine-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prodigi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prodigi/actions/get-photobook-spine-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sku": "BOOK-A4-L-HARD-M",
    "destinationCountryCode": "US",
    "numberOfPages": "50"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prodigi/actions/get-photobook-spine-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sku": "BOOK-A4-L-HARD-M",
      "destinationCountryCode": "US",
      "numberOfPages": "50"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sku` | string | yes | Photobook product SKU. Example: `BOOK-A4-L-HARD-M`. |
| `destinationCountryCode` | string | yes | Two-letter ISO country code for the destination country. Example: `US`. |
| `numberOfPages` | number | yes | Number of pages in the photobook. Example: `50`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `state` | string | no | Destination state, used when needed for the destination country. Example: `CA`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "widthMm": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `widthMm` | number | Required book spine width in millimeters. |

## Native endpoint

Through the native Prodigi API, this operation is `POST /products/spine` (base URL `https://api.prodigi.com/v4.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-photobook-spine-details.md) for the provider-specific parameters and requirements.

