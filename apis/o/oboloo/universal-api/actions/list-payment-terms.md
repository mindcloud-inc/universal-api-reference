# Oboloo: List Payment Terms

Retrieves payment terms from Oboloo.

```
POST https://connect.mindcloud.co/v2/universal/apps/oboloo/actions/list-payment-terms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oboloo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oboloo/actions/list-payment-terms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oboloo/actions/list-payment-terms/run', {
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
| `search` | string | no | Filter payment terms by name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": 1,
      "creator": {
        "documentId": {},
        "id": 1,
        "name": "Ava Chen",
        "userImage": {}
      },
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "status": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | object |  |
| `createdAt` | date |  |
| `createdBy` | number |  |
| `creator.documentId` | object |  |
| `creator.id` | number |  |
| `creator.name` | string |  |
| `creator.userImage` | object |  |
| `deletedAt` | date |  |
| `id` | number |  |
| `status` | number |  |
| `updatedAt` | date |  |
| `value` | string |  |

## Native endpoint

Through the native Oboloo API, this operation is `GET /configuration/getpaymentTerms` (base URL `https://mindcloudwizard20260330.oboloo.app/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payment-terms.md) for the provider-specific parameters and requirements.

