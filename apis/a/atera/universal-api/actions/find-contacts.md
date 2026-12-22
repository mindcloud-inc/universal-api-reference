# Atera: Find contacts

Finds contacts in Atera.

```
POST https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Atera `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchOptions.email` | string | no | Filter contacts by email address. Example: `person@example.com`. |
| `searchOptions.phone` | string | no | Filter contacts by phone number. Example: `+1 415 555 0100`. |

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

Through the native Atera API, this operation is `GET /api/v3/contacts` (base URL `https://app.atera.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/find-contacts.md) for the provider-specific parameters and requirements.

