# D-Tools SI: Get Project by Id



```
POST https://connect.mindcloud.co/v2/universal/apps/dToolsSI/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a D-Tools SI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dToolsSI/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dToolsSI/actions/get-project/run', {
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
| `id` | string | no |  |
| `includeImported` | boolean | no | Default: `false`. |
| `includeArchived` | boolean | no | Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "templateName": "Ava Chen",
      "items": [
        {}
      ],
      "packages": [
        {}
      ],
      "publishedOn": "string",
      "importedOn": "string",
      "publishedOnUnixTimeMs": 1,
      "id": "string",
      "integrationProjectId": "string",
      "client": "string",
      "clientId": "string",
      "integrationClientId": "string",
      "clientNumber": "string",
      "name": "Ava Chen",
      "number": "string",
      "quantityBased": true,
      "progress": "string",
      "assignedTo": "string",
      "salesRep": "string",
      "projectManager": "string",
      "designer": "string",
      "revision": 1,
      "currencyCode": "string",
      "currencyRate": 1,
      "cost": 1,
      "priceWithoutTax": 1,
      "margin": 1,
      "markup": 1,
      "tax": 1,
      "price": 1,
      "hours": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `templateName` | string |  |
| `items` | array<object> |  |
| `packages` | array<object> |  |
| `publishedOn` | string |  |
| `importedOn` | string |  |
| `publishedOnUnixTimeMs` | number |  |
| `id` | string |  |
| `integrationProjectId` | string |  |
| `client` | string |  |
| `clientId` | string |  |
| `integrationClientId` | string |  |
| `clientNumber` | string |  |
| `name` | string |  |
| `number` | string |  |
| `quantityBased` | boolean |  |
| `progress` | string |  |
| `assignedTo` | string |  |
| `salesRep` | string |  |
| `projectManager` | string |  |
| `designer` | string |  |
| `revision` | number |  |
| `currencyCode` | string |  |
| `currencyRate` | number |  |
| `cost` | number |  |
| `priceWithoutTax` | number |  |
| `margin` | number |  |
| `markup` | number |  |
| `tax` | number |  |
| `price` | number |  |
| `hours` | number |  |

## Native endpoint

Through the native D-Tools SI API, this operation is `GET https://api.d-tools.com/SI/Subscribe/Projects` (base URL `https://api.d-tools.com/SI/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

