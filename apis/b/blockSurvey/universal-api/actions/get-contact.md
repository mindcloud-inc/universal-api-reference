# BlockSurvey: Get Contact

Retrieves a contact from BlockSurvey.

```
POST https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlockSurvey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string",
    "listId": "string",
    "listPrivateKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string",
      "listId": "string",
      "listPrivateKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | ID of the team owning the list. |
| `listId` | string | yes | ID of the list containing the contact. |
| `listPrivateKey` | string | yes | Private key for decryption. |
| `recordId` | string | no | ID of the contact to retrieve. |
| `email` | string | no | Email of the contact to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactDetails": {
        "Country": "string",
        "Email": "ava@example.com",
        "First Name": "Ava Chen",
        "Last Name": "Ava Chen",
        "Phone Number": "string"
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
| `contactDetails` | object |  |
| `contactDetails.Country` | string |  |
| `contactDetails.Email` | string |  |
| `contactDetails.First Name` | string |  |
| `contactDetails.Last Name` | string |  |
| `contactDetails.Phone Number` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native BlockSurvey API, this operation is `POST /contact/get-contact` (base URL `https://api3.blocksurvey.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

