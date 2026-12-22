# Kylas CRM: Update Lead

Updates an existing lead in Kylas CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/kylasCRM/actions/update-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kylas CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kylasCRM/actions/update-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kylasCRM/actions/update-lead/run', {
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
| `leadId` | string | no | The Kylas lead ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aging": 1,
      "createdAt": "string",
      "createdBy": 1,
      "createdViaId": "string",
      "createdViaName": "Ava Chen",
      "createdViaType": "string",
      "id": 1,
      "lastName": "Chen",
      "latestActivityCreatedAt": "string",
      "metaData": {},
      "ownerId": 1,
      "recordActions": {},
      "score": 1,
      "updatedAt": "string",
      "updatedBy": 1,
      "updatedViaId": "string",
      "updatedViaName": "Ava Chen",
      "updatedViaType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aging` | number | Lead aging value reported by Kylas. |
| `createdAt` | string | UTC timestamp when the lead was created. |
| `createdBy` | number | User ID that created the lead. |
| `createdViaId` | string | Identifier for the source that created the lead. |
| `createdViaName` | string | Display name of the source that created the lead. |
| `createdViaType` | string | Type of the source that created the lead. |
| `id` | number | Kylas lead ID. |
| `lastName` | string | Lead last name. |
| `latestActivityCreatedAt` | string | Timestamp of the latest activity on the lead. |
| `metaData` | object | Additional Kylas metadata for related display names. |
| `ownerId` | number | Owner user ID for the lead. |
| `recordActions` | object | Action permissions available on this lead record. |
| `score` | number | Kylas lead score. |
| `updatedAt` | string | UTC timestamp when the lead was last updated. |
| `updatedBy` | number | User ID that last updated the lead. |
| `updatedViaId` | string | Identifier for the source that last updated the lead. |
| `updatedViaName` | string | Display name of the source that last updated the lead. |
| `updatedViaType` | string | Type of the source that last updated the lead. |

## Native endpoint

Through the native Kylas CRM API, this operation is `PUT /leads/{leadId}` (base URL `https://api.kylas.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-lead.md) for the provider-specific parameters and requirements.

