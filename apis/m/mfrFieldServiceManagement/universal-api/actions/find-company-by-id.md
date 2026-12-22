# mfr Field Service Management: Find Company by ID

Finds a company in mfr Field Service Management by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/mfrFieldServiceManagement/actions/find-company-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a mfr Field Service Management `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mfrFieldServiceManagement/actions/find-company-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mfrFieldServiceManagement/actions/find-company-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `id` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingAddress": {},
      "customValues": [
        {}
      ],
      "dateModified": "2026-05-07T12:00:00.000Z",
      "dateOfCreation": "string",
      "externalId": "string",
      "id": 1,
      "isEmailInvoicingActive": true,
      "isOwner": true,
      "isPhysicalPerson": true,
      "isSupplier": true,
      "location": {},
      "mainContactId": "string",
      "mappingId": "string",
      "name": "Ava Chen",
      "note": "string",
      "quickSearch": "string",
      "supportFax": "string",
      "supportMail": "string",
      "supportTelephone": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingAddress` | object |  |
| `customValues` | array<object> |  |
| `dateModified` | date |  |
| `dateOfCreation` | string |  |
| `externalId` | string |  |
| `id` | number |  |
| `isEmailInvoicingActive` | boolean |  |
| `isOwner` | boolean |  |
| `isPhysicalPerson` | boolean |  |
| `isSupplier` | boolean |  |
| `location` | object |  |
| `mainContactId` | string |  |
| `mappingId` | string |  |
| `name` | string |  |
| `note` | string |  |
| `quickSearch` | string |  |
| `supportFax` | string |  |
| `supportMail` | string |  |
| `supportTelephone` | string |  |
| `version` | number |  |

## Native endpoint

Through the native mfr Field Service Management API, this operation is `GET Companies?$filter=Id eq {{id}}L` (base URL `https://portal.mobilefieldreport.com/odata`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-company-by-id.md) for the provider-specific parameters and requirements.

