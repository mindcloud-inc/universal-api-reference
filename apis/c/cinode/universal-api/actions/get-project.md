# Cinode: Get Project

Retrieves a project from Cinode.

```
POST https://connect.mindcloud.co/v2/universal/apps/cinode/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cinode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cinode/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": 1,
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cinode/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": 1,
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | yes | Cinode company ID. |
| `id` | number | yes | Project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyId": 1,
      "contractValue": 1,
      "createdDateTime": "2026-05-07T12:00:00.000Z",
      "customerId": 1,
      "customerIdentifier": "string",
      "description": "string",
      "estimatedValue": 1,
      "externalId": "string",
      "id": 1,
      "identifier": "string",
      "internalId": "string",
      "lastTouchDateTime": "2026-05-07T12:00:00.000Z",
      "probability": 1,
      "seoId": "string",
      "title": "string",
      "updatedDateTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyId` | number |  |
| `contractValue` | number |  |
| `createdDateTime` | date |  |
| `customerId` | number |  |
| `customerIdentifier` | string |  |
| `description` | string |  |
| `estimatedValue` | number |  |
| `externalId` | string |  |
| `id` | number |  |
| `identifier` | string |  |
| `internalId` | string |  |
| `lastTouchDateTime` | date |  |
| `probability` | number |  |
| `seoId` | string |  |
| `title` | string |  |
| `updatedDateTime` | date |  |

## Native endpoint

Through the native Cinode API, this operation is `GET /v0.1/companies/:companyId/projects/:id` (base URL `https://api.cinode.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

