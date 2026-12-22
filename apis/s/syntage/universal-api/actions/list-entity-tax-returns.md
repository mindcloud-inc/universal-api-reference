# Syntage: List Entity Tax Returns

Retrieves tax returns for an entity in Syntage.

```
POST https://connect.mindcloud.co/v2/universal/apps/syntage/actions/list-entity-tax-returns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Syntage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syntage/actions/list-entity-tax-returns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/syntage/actions/list-entity-tax-returns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityId` | string | yes | The Syntage entity identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@id": "string",
      "@type": "string",
      "captureLine": "string",
      "complementary": "string",
      "createdAt": "string",
      "files": [
        {}
      ],
      "fiscalYear": "string",
      "id": "string",
      "intervalUnit": "string",
      "operationNumber": 1,
      "payment": {},
      "period": "string",
      "presentedAt": "2026-05-07T12:00:00.000Z",
      "taxpayer": {},
      "type": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@id` | string |  |
| `@type` | string |  |
| `captureLine` | string |  |
| `complementary` | string |  |
| `createdAt` | string |  |
| `files` | array<object> |  |
| `fiscalYear` | string |  |
| `id` | string |  |
| `intervalUnit` | string |  |
| `operationNumber` | number |  |
| `payment` | object |  |
| `period` | string |  |
| `presentedAt` | date |  |
| `taxpayer` | object |  |
| `type` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Syntage API, this operation is `GET /entities/:entityId/tax-returns` (base URL `https://api.sandbox.syntage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entity-tax-returns.md) for the provider-specific parameters and requirements.

