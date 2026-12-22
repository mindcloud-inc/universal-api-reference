# CATS: Get Contact

Retrieves details for a contact in CATS.

```
POST https://connect.mindcloud.co/v2/universal/apps/cATS/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CATS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cATS/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "47087446"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cATS/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "47087446"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The ID of the contact to return. Example: `47087446`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "city": "string",
        "postalCode": "string",
        "state": "string",
        "street": "string"
      },
      "companyId": 1,
      "countryCode": "string",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateModified": "2026-05-07T12:00:00.000Z",
      "emails": {
        "primary": "ava@example.com",
        "secondary": "ava@example.com"
      },
      "enteredById": 1,
      "firstName": "Ava",
      "hasLeftCompany": true,
      "id": 1,
      "isHot": true,
      "lastName": "Chen",
      "notes": "string",
      "ownerId": 1,
      "phones": {
        "cell": "string",
        "other": "string",
        "work": "string"
      },
      "reportsToId": 1,
      "statusId": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address.city` | string |  |
| `address.postalCode` | string |  |
| `address.state` | string |  |
| `address.street` | string |  |
| `companyId` | number |  |
| `countryCode` | string |  |
| `dateCreated` | date |  |
| `dateModified` | date |  |
| `emails.primary` | string |  |
| `emails.secondary` | string |  |
| `enteredById` | number |  |
| `firstName` | string |  |
| `hasLeftCompany` | boolean |  |
| `id` | number |  |
| `isHot` | boolean |  |
| `lastName` | string |  |
| `notes` | string |  |
| `ownerId` | number |  |
| `phones.cell` | string |  |
| `phones.other` | string |  |
| `phones.work` | string |  |
| `reportsToId` | number |  |
| `statusId` | number |  |
| `title` | string |  |

## Native endpoint

Through the native CATS API, this operation is `GET /contacts/:id` (base URL `https://api.catsone.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

