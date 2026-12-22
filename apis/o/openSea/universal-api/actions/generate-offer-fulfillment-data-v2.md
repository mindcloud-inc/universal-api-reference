# OpenSea: Fulfill Offer

Retrieves offer fulfillment data from OpenSea.

```
POST https://connect.mindcloud.co/v2/universal/apps/openSea/actions/generate-offer-fulfillment-data-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenSea `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSea/actions/generate-offer-fulfillment-data-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "offer": {},
    "fulfiller": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openSea/actions/generate-offer-fulfillment-data-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "offer": {},
      "fulfiller": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `offer` | object | yes |  |
| `fulfiller` | object | yes |  |
| `consideration` | object | no |  |
| `unitsToFill` | number | no | Optional quantity of units to fulfill; defaults to 1 for offers |
| `includeOptionalCreatorFees` | boolean | no | Whether to include optional creator fees in the fulfillment. If creator fees are already required, this is a no-op. Defaults to false. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object |  |

## Native endpoint

Through the native OpenSea API, this operation is `POST /api/v2/offers/fulfillment_data` (base URL `https://api.opensea.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-offer-fulfillment-data-v2.md) for the provider-specific parameters and requirements.

