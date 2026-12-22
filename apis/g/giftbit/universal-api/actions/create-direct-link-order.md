# Giftbit: Create Direct Link Order

Creates a direct link reward order in Giftbit.

```
POST https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/create-direct-link-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Giftbit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/create-direct-link-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "priceInCents": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/create-direct-link-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "priceInCents": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `priceInCents` | number | yes |  |
| `brandCodes[]` | array<string> | no |  |
| `region` | string | no |  |
| `linkCount` | number | no |  |
| `expiry` | date | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign": {},
      "direct_links": [
        "https://example.com"
      ],
      "info": {},
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign` | object |  |
| `direct_links` | array<string> |  |
| `info` | object |  |
| `status` | number |  |

## Native endpoint

Through the native Giftbit API, this operation is `POST /direct_links` (base URL `https://api-testbed.giftbit.com/papi/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-direct-link-order.md) for the provider-specific parameters and requirements.

