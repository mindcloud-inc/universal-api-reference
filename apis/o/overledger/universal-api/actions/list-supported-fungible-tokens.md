# Overledger: List Supported Fungible Tokens



```
POST https://connect.mindcloud.co/v2/universal/apps/overledger/actions/list-supported-fungible-tokens/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Overledger `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/overledger/actions/list-supported-fungible-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/overledger/actions/list-supported-fungible-tokens/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | no | Optional Overledger location filter, when supported by the endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contractType": "string",
      "decimalPlaces": 1,
      "documentationUrl": "https://example.com",
      "functions": [
        {}
      ],
      "location": {},
      "smartContractId": "string",
      "unit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contractType` | string | Token contract standard or type. |
| `decimalPlaces` | number | Number of decimal places supported by the token. |
| `documentationUrl` | string | Overledger documentation URL for the token, when returned. |
| `functions` | array<object> | Supported token functions. |
| `location` | object | Supported blockchain location. |
| `smartContractId` | string | Token smart contract identifier when provided. |
| `unit` | string | Token unit or symbol returned by Overledger. |

## Native endpoint

Through the native Overledger API, this operation is `GET /v2/tokens/fungible` (base URL `https://api.overledger.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supported-fungible-tokens.md) for the provider-specific parameters and requirements.

