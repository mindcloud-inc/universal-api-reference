# eGestor: Get Purchase

Retrieves details for a purchase from eGestor.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/get-purchase/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eGestor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/get-purchase/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "codigo": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/get-purchase/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "codigo": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `codigo` | number | yes | Código da compra. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ativo": 1,
      "codCompraXML": 1,
      "codContato": 1,
      "codigo": 1,
      "dtCad": "2026-05-07T12:00:00.000Z",
      "dtCompra": "2026-05-07T12:00:00.000Z",
      "dtEntrega": "2026-05-07T12:00:00.000Z",
      "extDesp": 1,
      "extFrete": 1,
      "extST": 1,
      "financeiros": [
        {
          "codBoleto": 1,
          "codCaixa": 1,
          "codigo": 1,
          "codRecibo": 1,
          "descricao": "string",
          "dtComp": "2026-05-07T12:00:00.000Z",
          "dtVenc": "2026-05-07T12:00:00.000Z",
          "situacao": 1,
          "valor": 1
        }
      ],
      "nomeContato": "string",
      "numNota": "string",
      "obs": "string",
      "produtos": [
        {
          "codigo": 1,
          "codigoProprio": "string",
          "codProduto": 1,
          "custoBruto": 1,
          "custoCadProd": 1,
          "descricao": "string",
          "obs": "string",
          "quant": 1,
          "valorIPI": 1,
          "valorST": 1,
          "vDesc": 1
        }
      ],
      "situacao": 1,
      "valorTotal": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ativo` | number |  |
| `codCompraXML` | number |  |
| `codContato` | number |  |
| `codigo` | number |  |
| `dtCad` | date |  |
| `dtCompra` | date |  |
| `dtEntrega` | date |  |
| `extDesp` | number |  |
| `extFrete` | number |  |
| `extST` | number |  |
| `financeiros[].codBoleto` | number |  |
| `financeiros[].codCaixa` | number |  |
| `financeiros[].codigo` | number |  |
| `financeiros[].codRecibo` | number |  |
| `financeiros[].descricao` | string |  |
| `financeiros[].dtComp` | date |  |
| `financeiros[].dtVenc` | date |  |
| `financeiros[].situacao` | number |  |
| `financeiros[].valor` | number |  |
| `nomeContato` | string |  |
| `numNota` | string |  |
| `obs` | string |  |
| `produtos[].codigo` | number |  |
| `produtos[].codigoProprio` | string |  |
| `produtos[].codProduto` | number |  |
| `produtos[].custoBruto` | number |  |
| `produtos[].custoCadProd` | number |  |
| `produtos[].descricao` | string |  |
| `produtos[].obs` | string |  |
| `produtos[].quant` | number |  |
| `produtos[].valorIPI` | number |  |
| `produtos[].valorST` | number |  |
| `produtos[].vDesc` | number |  |
| `situacao` | number |  |
| `valorTotal` | number |  |

## Native endpoint

Through the native eGestor API, this operation is `GET /compras/:codigo` (base URL `https://api.egestor.com.br/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-purchase.md) for the provider-specific parameters and requirements.

