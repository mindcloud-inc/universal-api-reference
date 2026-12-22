# Docage: List Contacts

Retrieves accessible contacts from Docage.

```
POST https://connect.mindcloud.co/v2/universal/apps/docage/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docage/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docage/actions/list-contacts/run', {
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
      "BoxContacts": [
        "string"
      ],
      "Boxes": [
        "string"
      ],
      "Civility": "string",
      "Company": "string",
      "Country": "string",
      "Email": "ava@example.com",
      "FirstName": "Ava",
      "Gender": 1,
      "Job": "string",
      "Language": 1,
      "LastName": "Chen",
      "Mobile": "string",
      "Phone": "string",
      "TransactionMembers": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BoxContacts` | array |  |
| `Boxes` | array |  |
| `Civility` | string |  |
| `Company` | string |  |
| `Country` | string |  |
| `Email` | string |  |
| `FirstName` | string |  |
| `Gender` | number |  |
| `Job` | string |  |
| `Language` | number |  |
| `LastName` | string |  |
| `Mobile` | string |  |
| `Phone` | string |  |
| `TransactionMembers` | array |  |

## Native endpoint

Through the native Docage API, this operation is `GET /Contacts` (base URL `https://api.docage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

