# ChargeDesk: Retrieve Charge Items

Retrieves charge items from ChargeDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeDesk/actions/retrieve-charge-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeDesk/actions/retrieve-charge-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chargeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeDesk/actions/retrieve-charge-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chargeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chargeId` | string | yes | Charge ID whose line items should be retrieved. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "items": [
          {}
        ],
        "taxes": [
          {}
        ]
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.items` | array<object> |  |
| `data.taxes` | array<object> |  |
| `success` | boolean |  |

## Native endpoint

Through the native ChargeDesk API, this operation is `GET /charges/:CHARGE_ID/items` (base URL `https://api.chargedesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-charge-items.md) for the provider-specific parameters and requirements.

