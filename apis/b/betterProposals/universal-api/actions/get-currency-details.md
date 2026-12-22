# Better Proposals: Get Currency Details

Retrieves currency details from Better Proposals.

```
POST https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-currency-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Better Proposals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-currency-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "currencyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-currency-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "currencyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currencyId` | string | yes | The Better Proposals currency ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currencyCode": "string",
      "currencyName": "Ava Chen",
      "currencySymbol": "string",
      "id": "string",
      "paypalSupport": "string",
      "stripeSupport": "string",
      "zeroDecimal": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currencyCode` | string |  |
| `currencyName` | string |  |
| `currencySymbol` | string |  |
| `id` | string |  |
| `paypalSupport` | string |  |
| `stripeSupport` | string |  |
| `zeroDecimal` | string |  |

## Native endpoint

Through the native Better Proposals API, this operation is `GET /currency/:CURRENCY_ID` (base URL `https://api.betterproposals.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-currency-details.md) for the provider-specific parameters and requirements.

