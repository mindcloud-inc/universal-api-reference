# Less Annoying CRM: Get Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Less Annoying CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | string | yes | The contact or company Id to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedTo": 1,
      "backgroundInfo": "string",
      "companyId": "string",
      "companyMetaData": {
        "companyName": "Ava Chen"
      },
      "companyName": "Ava Chen",
      "contactId": "string",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "isCompany": true,
      "jobTitle": "string",
      "lastUpdate": "2026-05-07T12:00:00.000Z",
      "name": {
        "firstName": "Ava",
        "lastName": "Chen",
        "middleName": "Ava Chen",
        "salutation": "Ava Chen",
        "suffix": "Ava Chen"
      },
      "userMetaData": {
        "firstName": "Ava",
        "lastName": "Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedTo` | number |  |
| `backgroundInfo` | string |  |
| `companyId` | string |  |
| `companyMetaData.companyName` | string |  |
| `companyName` | string |  |
| `contactId` | string |  |
| `dateCreated` | date |  |
| `isCompany` | boolean |  |
| `jobTitle` | string |  |
| `lastUpdate` | date |  |
| `name.firstName` | string |  |
| `name.lastName` | string |  |
| `name.middleName` | string |  |
| `name.salutation` | string |  |
| `name.suffix` | string |  |
| `userMetaData.firstName` | string |  |
| `userMetaData.lastName` | string |  |

## Native endpoint

Through the native Less Annoying CRM API, this operation is `POST /` (base URL `https://api.lessannoyingcrm.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

