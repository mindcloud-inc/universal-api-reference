# Conta Azul: Get Connected Company



```
POST https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-connected-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conta Azul `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-connected-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-connected-company/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "dataFundacao": "2026-05-07T12:00:00.000Z",
      "documento": "string",
      "email": "ava@example.com",
      "nomeFantasia": "string",
      "razaoSocial": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataFundacao` | date | Founding date of the connected company. |
| `documento` | string | Brazilian company document number (CNPJ). |
| `email` | string | Primary company email address. |
| `nomeFantasia` | string | Trade name of the connected company. |
| `razaoSocial` | string | Registered legal name of the connected company. |

## Native endpoint

Through the native Conta Azul API, this operation is `GET /v1/pessoas/conta-conectada` (base URL `https://api-v2.contaazul.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-connected-company.md) for the provider-specific parameters and requirements.

