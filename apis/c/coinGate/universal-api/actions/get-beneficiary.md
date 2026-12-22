# CoinGate: Get Beneficiary

Retrieves a beneficiary from CoinGate by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/get-beneficiary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinGate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/get-beneficiary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/get-beneficiary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `id` | string | yes | CoinGate beneficiary ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "beneficiaryType": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "surname": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `beneficiaryType` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `surname` | string |  |

## Native endpoint

Through the native CoinGate API, this operation is `GET /beneficiaries/:id` (base URL `https://api.coingate.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-beneficiary.md) for the provider-specific parameters and requirements.

