# Conta Azul Universal API Examples

These examples use the MindCloud API key and Conta Azul connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Connected Company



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

Example response:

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

See the full [Get Connected Company action reference](actions/get-connected-company.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/contaAzulAPI/latest/actions/get-connected-company).
