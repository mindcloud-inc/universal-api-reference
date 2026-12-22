# Sponsy: Update Publication Slot Price

Updates a publication slot price in Sponsy.

```
POST https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/update-publication-slot-price/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sponsy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/update-publication-slot-price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicationId": "string",
    "slotId": "string",
    "price": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/update-publication-slot-price/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publicationId": "string",
      "slotId": "string",
      "price": 1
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
| `price` | number | yes | New slot price. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobId": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobId` | string |  |
| `message` | string |  |

## Native endpoint

Through the native Sponsy API, this operation is `PATCH /v1/publications/:publicationId/slots/:slotId` (base URL `https://api.getsponsy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-publication-slot-price.md) for the provider-specific parameters and requirements.

