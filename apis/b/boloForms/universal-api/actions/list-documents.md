# BoloForms: List Documents

Retrieves documents from BoloForms.

```
POST https://connect.mindcloud.co/v2/universal/apps/boloForms/actions/list-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BoloForms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boloForms/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boloForms/actions/list-documents/run', {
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
      "authorEmail": "ava@example.com",
      "createdAt": "string",
      "createdBy": {},
      "documentId": "string",
      "documentName": "Ava Chen",
      "documentUrl": "https://example.com",
      "history": [
        {}
      ],
      "Id": "string",
      "isAllSigned": true,
      "isArchived": true,
      "isSigningOrderData": true,
      "metafields": {},
      "pagesCount": 1,
      "respondentsOfDoc": [
        {}
      ],
      "roles": [
        {}
      ],
      "schemaFieldsCount": 1,
      "sentViaSMS": true,
      "settings": {},
      "signType": "string",
      "status": "string",
      "totalRespondants": 1,
      "totalSignedRespondants": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authorEmail` | string |  |
| `createdAt` | string |  |
| `createdBy` | object |  |
| `documentId` | string |  |
| `documentName` | string |  |
| `documentUrl` | string |  |
| `history` | array<object> |  |
| `Id` | string |  |
| `isAllSigned` | boolean |  |
| `isArchived` | boolean |  |
| `isSigningOrderData` | boolean |  |
| `metafields` | object |  |
| `pagesCount` | number |  |
| `respondentsOfDoc` | array<object> |  |
| `roles` | array<object> |  |
| `schemaFieldsCount` | number |  |
| `sentViaSMS` | boolean |  |
| `settings` | object |  |
| `signType` | string |  |
| `status` | string |  |
| `totalRespondants` | number |  |
| `totalSignedRespondants` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native BoloForms API, this operation is `GET /get-documents` (base URL `https://sapi.boloforms.com/signature`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-documents.md) for the provider-specific parameters and requirements.

