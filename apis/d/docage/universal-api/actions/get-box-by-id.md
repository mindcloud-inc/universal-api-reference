# Docage: Get Box By ID

Retrieves a box from Docage by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/docage/actions/get-box-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docage/actions/get-box-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docage/actions/get-box-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Docage box ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ArchiveEndDate": "string",
      "ArchiveStartDate": "string",
      "BoxFiles": [
        "string"
      ],
      "ContactsNb": 1,
      "CreatorId": "string",
      "CreatorName": "Ava Chen",
      "Description": "string",
      "DocageUsersNb": 1,
      "DocumentsNb": 1,
      "EntityState": 1,
      "Name": "Ava Chen",
      "Notes": "string",
      "ParentOrganizationId": "string",
      "TransactionsNb": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ArchiveEndDate` | string |  |
| `ArchiveStartDate` | string |  |
| `BoxFiles` | array |  |
| `ContactsNb` | number |  |
| `CreatorId` | string |  |
| `CreatorName` | string |  |
| `Description` | string |  |
| `DocageUsersNb` | number |  |
| `DocumentsNb` | number |  |
| `EntityState` | number |  |
| `Name` | string |  |
| `Notes` | string |  |
| `ParentOrganizationId` | string |  |
| `TransactionsNb` | number |  |

## Native endpoint

Through the native Docage API, this operation is `GET /Boxes/ById/:id` (base URL `https://api.docage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-box-by-id.md) for the provider-specific parameters and requirements.

