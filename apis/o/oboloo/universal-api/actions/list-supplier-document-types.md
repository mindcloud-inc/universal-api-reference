# Oboloo: List Supplier Document Types

Retrieves supplier document types from Oboloo.

```
POST https://connect.mindcloud.co/v2/universal/apps/oboloo/actions/list-supplier-document-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oboloo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oboloo/actions/list-supplier-document-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oboloo/actions/list-supplier-document-types/run', {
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
| `search` | string | no | Filter supplier document types by name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": 1,
      "createdType": 1,
      "creator": {
        "documentId": {},
        "id": 1,
        "name": "Ava Chen",
        "userImage": {}
      },
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `createdBy` | number |  |
| `createdType` | number |  |
| `creator.documentId` | object |  |
| `creator.id` | number |  |
| `creator.name` | string |  |
| `creator.userImage` | object |  |
| `deletedAt` | date |  |
| `id` | number |  |
| `name` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Oboloo API, this operation is `GET /configuration/get-suppliers-document-Types` (base URL `https://mindcloudwizard20260330.oboloo.app/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supplier-document-types.md) for the provider-specific parameters and requirements.

