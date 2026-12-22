# TrueLayer: Search Payment Providers

Searches payment providers in TrueLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/search-payment-providers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrueLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/search-payment-providers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "countries[]": [
      "string"
    ],
    "currencies[]": [
      "string"
    ],
    "authorization_flow": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/search-payment-providers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "countries[]": ["string"],
      "currencies[]": ["string"],
      "authorization_flow": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countries[]` | array<string> | yes | ISO 3166-1 alpha-2 country codes to search payment providers for, such as GB. |
| `currencies[]` | array<string> | yes | ISO 4217 currency codes to search payment providers for, such as GBP. |
| `authorization_flow` | object | yes | Authorization flow filter. Example: {"configuration":{"redirect":{}}}. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countries": [
        "string"
      ],
      "display_name": "Ava Chen",
      "icon_uri": "string",
      "id": "string",
      "schemes": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countries` | array<string> |  |
| `display_name` | string |  |
| `icon_uri` | string |  |
| `id` | string |  |
| `schemes` | array<object> |  |

## Native endpoint

Through the native TrueLayer API, this operation is `POST /v3/payments-providers/search` (base URL `https://api.truelayer-sandbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-payment-providers.md) for the provider-specific parameters and requirements.

