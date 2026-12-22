# Atera: Get contact

Retrieves a contact from Atera by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/atera/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Atera `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atera/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atera/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | number | yes | System contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Archived": true,
      "CreatedOn": "string",
      "CustomerID": 1,
      "CustomerName": "Ava Chen",
      "Email": "ava@example.com",
      "EndUserID": 1,
      "Firstname": "Ava",
      "InIgnoreMode": true,
      "IsContactPerson": true,
      "JobTitle": "string",
      "LastModified": "string",
      "Lastname": "Chen",
      "Phone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Archived` | boolean |  |
| `CreatedOn` | string |  |
| `CustomerID` | number |  |
| `CustomerName` | string |  |
| `Email` | string |  |
| `EndUserID` | number |  |
| `Firstname` | string |  |
| `InIgnoreMode` | boolean |  |
| `IsContactPerson` | boolean |  |
| `JobTitle` | string |  |
| `LastModified` | string |  |
| `Lastname` | string |  |
| `Phone` | string |  |

## Native endpoint

Through the native Atera API, this operation is `GET /api/v3/contacts/:contactId` (base URL `https://app.atera.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

