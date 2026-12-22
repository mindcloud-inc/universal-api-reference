# Sponsy: Get Publication Slot

Retrieves a publication slot from Sponsy.

```
POST https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/get-publication-slot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sponsy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/get-publication-slot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicationId": "string",
    "slotId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/get-publication-slot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publicationId": "string",
      "slotId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `publicationId` | string | yes | Publication ID from Sponsy. |
| `slotId` | string | yes | Publication slot ID from Sponsy. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clicks": 1,
      "ctor": 1,
      "ctr": 1,
      "currentPrice": 1,
      "date": "string",
      "hasAssets": true,
      "hasMetrics": true,
      "id": "string",
      "openRate": 1,
      "placementId": "string",
      "price": 1,
      "priceType": "string",
      "publicationId": "string",
      "tctor": 1,
      "tctr": 1,
      "totalOpens": 1,
      "totalSends": 1,
      "trackingNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clicks` | number |  |
| `ctor` | number |  |
| `ctr` | number |  |
| `currentPrice` | number |  |
| `date` | string |  |
| `hasAssets` | boolean |  |
| `hasMetrics` | boolean |  |
| `id` | string |  |
| `openRate` | number |  |
| `placementId` | string |  |
| `price` | number |  |
| `priceType` | string |  |
| `publicationId` | string |  |
| `tctor` | number |  |
| `tctr` | number |  |
| `totalOpens` | number |  |
| `totalSends` | number |  |
| `trackingNumber` | string |  |

## Native endpoint

Through the native Sponsy API, this operation is `GET /v1/publications/:publicationId/slots/:slotId` (base URL `https://api.getsponsy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-publication-slot.md) for the provider-specific parameters and requirements.

