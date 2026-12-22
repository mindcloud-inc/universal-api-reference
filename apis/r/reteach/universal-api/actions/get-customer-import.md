# Reteach: Get Customer Import



```
POST https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-customer-import/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reteach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-customer-import/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerImportId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-customer-import/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerImportId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerImportId` | string | yes | The id of the customer import job. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedAt": "string",
      "failedAt": "string",
      "failedCount": 1,
      "failedRows": [
        {}
      ],
      "id": "string",
      "isSendAcademyInvitationEnabled": true,
      "isTagSyncEnabled": true,
      "mode": "string",
      "originalFilename": "Ava Chen",
      "size": 1,
      "startedAt": "string",
      "successCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedAt` | string |  |
| `failedAt` | string |  |
| `failedCount` | number |  |
| `failedRows` | array<object> |  |
| `id` | string |  |
| `isSendAcademyInvitationEnabled` | boolean |  |
| `isTagSyncEnabled` | boolean |  |
| `mode` | string |  |
| `originalFilename` | string |  |
| `size` | number |  |
| `startedAt` | string |  |
| `successCount` | number |  |

## Native endpoint

Through the native Reteach API, this operation is `GET /customer-import/{customerImportId}` (base URL `https://api.reteach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-import.md) for the provider-specific parameters and requirements.

