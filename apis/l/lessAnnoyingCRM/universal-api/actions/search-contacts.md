# Less Annoying CRM: Search Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Less Annoying CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/search-contacts/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchTerms` | string | no | Values to search for in record fields. |
| `requiresWriteAccess` | boolean | no | Only return contacts the connected user can edit. |
| `recordTypeFilter` | string | no | Limit results to Contacts or Companies. |
| `ownerFilter` | string | no | JSON array of UserIds to filter assigned contacts. |
| `sortBy` | string | no | Field used for sorting. |
| `sortDirection` | string | no | Ascending or Descending sort order. |
| `advancedFilters` | string | no | JSON array of advanced filter objects. |
| `maxNumberOfResults` | number | no | Maximum number of results to return. |
| `page` | number | no | Pagination page number starting at 1. |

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

Through the native Less Annoying CRM API, this operation is `POST /` (base URL `https://api.lessannoyingcrm.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

