# Recommand: Update Company Document Type

Updates an existing company document type in Recommand.

```
POST https://connect.mindcloud.co/v2/universal/apps/recommand/actions/update-company-document-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recommand `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/update-company-document-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyid": "string",
    "doctypeid": "string",
    "documenttypeid": "string",
    "processid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/update-company-document-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyid": "string",
      "doctypeid": "string",
      "documenttypeid": "string",
      "processid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyid` | string | yes | companyId parameter. |
| `doctypeid` | string | yes | The ID of the document type to update |
| `documenttypeid` | string | yes | documentTypeId parameter. |
| `processid` | string | yes | The ID of the process to update |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documentType": {
        "companyId": "string",
        "createdAt": "string",
        "docTypeId": "string",
        "id": "string",
        "processId": "string",
        "updatedAt": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documentType` | object |  |
| `documentType.companyId` | string |  |
| `documentType.createdAt` | string |  |
| `documentType.docTypeId` | string |  |
| `documentType.id` | string |  |
| `documentType.processId` | string |  |
| `documentType.updatedAt` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Recommand API, this operation is `PUT /api/v1/companies/:companyId/document-types/:documentTypeId` (base URL `https://app.recommand.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-company-document-type.md) for the provider-specific parameters and requirements.

