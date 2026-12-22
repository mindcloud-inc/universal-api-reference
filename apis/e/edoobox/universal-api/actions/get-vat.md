# Edoobox: Get Vat

Retrieves details for a VAT rate from Edoobox.

```
POST https://connect.mindcloud.co/v2/universal/apps/edoobox/actions/get-vat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Edoobox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edoobox/actions/get-vat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vatId": "vat_648528185726_254729455"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edoobox/actions/get-vat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vatId": "vat_648528185726_254729455"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vatId` | string | yes | The edoobox VAT ID. Default: `vat_648528185726_254729455`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "b2b": true,
      "country": "string",
      "default": true,
      "description": "string",
      "id": "string",
      "lastChange": "2026-05-07T12:00:00.000Z",
      "status": true,
      "vatNumber": "string",
      "vatPercent": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `b2b` | boolean |  |
| `country` | string |  |
| `default` | boolean |  |
| `description` | string |  |
| `id` | string |  |
| `lastChange` | date |  |
| `status` | boolean |  |
| `vatNumber` | string |  |
| `vatPercent` | number |  |

## Native endpoint

Through the native Edoobox API, this operation is `GET /vat/:vat_id` (base URL `https://app2.edoobox.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-vat.md) for the provider-specific parameters and requirements.

