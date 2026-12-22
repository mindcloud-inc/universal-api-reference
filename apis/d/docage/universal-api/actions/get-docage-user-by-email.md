# Docage: Get Docage User By Email

Retrieves a user from Docage by email.

```
POST https://connect.mindcloud.co/v2/universal/apps/docage/actions/get-docage-user-by-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docage/actions/get-docage-user-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docage/actions/get-docage-user-by-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The Docage user email address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AlertEnabled": true,
      "ApplicationUserId": "string",
      "Company": "string",
      "CourrierEnabled": true,
      "EbpUserName": "Ava Chen",
      "Email": "ava@example.com",
      "FirstName": "Ava",
      "GdprEnabled": true,
      "Gender": 1,
      "Job": "string",
      "Language": 1,
      "LastName": "Chen",
      "SignatureEnabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AlertEnabled` | boolean |  |
| `ApplicationUserId` | string |  |
| `Company` | string |  |
| `CourrierEnabled` | boolean |  |
| `EbpUserName` | string |  |
| `Email` | string |  |
| `FirstName` | string |  |
| `GdprEnabled` | boolean |  |
| `Gender` | number |  |
| `Job` | string |  |
| `Language` | number |  |
| `LastName` | string |  |
| `SignatureEnabled` | boolean |  |

## Native endpoint

Through the native Docage API, this operation is `GET /DocageUsers/byemail/:email` (base URL `https://api.docage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-docage-user-by-email.md) for the provider-specific parameters and requirements.

