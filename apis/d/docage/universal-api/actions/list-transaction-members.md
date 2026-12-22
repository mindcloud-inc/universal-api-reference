# Docage: List Transaction Members

Retrieves the members of a Docage transaction.

```
POST https://connect.mindcloud.co/v2/universal/apps/docage/actions/list-transaction-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docage/actions/list-transaction-members/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docage/actions/list-transaction-members/run', {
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
| `id` | string | yes | The Docage transaction ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Company": "string",
      "ContactId": "string",
      "DocageUserId": "string",
      "Email": "ava@example.com",
      "FirstName": "Ava",
      "FriendlyName": "Ava Chen",
      "IsFollower": true,
      "IsFormFiller": true,
      "IsSignatory": true,
      "IsValidator": true,
      "LastName": "Chen",
      "MemberRole": 1,
      "Mobile": "string",
      "Phone": "string",
      "SignMode": 1,
      "TransactionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Company` | string |  |
| `ContactId` | string |  |
| `DocageUserId` | string |  |
| `Email` | string |  |
| `FirstName` | string |  |
| `FriendlyName` | string |  |
| `IsFollower` | boolean |  |
| `IsFormFiller` | boolean |  |
| `IsSignatory` | boolean |  |
| `IsValidator` | boolean |  |
| `LastName` | string |  |
| `MemberRole` | number |  |
| `Mobile` | string |  |
| `Phone` | string |  |
| `SignMode` | number |  |
| `TransactionId` | string |  |

## Native endpoint

Through the native Docage API, this operation is `GET /Transactions/GetTransactionMembers/:id` (base URL `https://api.docage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transaction-members.md) for the provider-specific parameters and requirements.

