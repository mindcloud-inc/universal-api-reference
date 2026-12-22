# EasyPost: Insure Shipment

Creates shipping insurance for a shipment in EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/insure-shipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/insure-shipment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "amount": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/insure-shipment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "amount": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `amount` | string | yes | Insurance amount to add to the shipment. |
| `id` | string | yes | EasyPost Shipment ID, beginning with shp_. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fees": [
        {}
      ],
      "id": "string",
      "insurance": "string",
      "mode": "string",
      "object": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fees` | array<object> |  |
| `id` | string |  |
| `insurance` | string |  |
| `mode` | string |  |
| `object` | string |  |

## Native endpoint

Through the native EasyPost API, this operation is `POST /shipments/:id/insure` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/insure-shipment.md) for the provider-specific parameters and requirements.

