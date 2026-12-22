# Salesmate: Get Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/salesmate/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesmate/actions/get-contact/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesmate/actions/get-contact/run', {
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
| `contactId` | number | yes | Salesmate contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": {},
      "description": "string",
      "designation": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "isDeleted": true,
      "lastModifiedAt": "2026-05-07T12:00:00.000Z",
      "lastModifiedBy": {},
      "lastName": "Chen",
      "lastNoteAddedBy": {},
      "mobile": "string",
      "name": "Ava Chen",
      "openActivities": 1,
      "openDealCount": 1,
      "owner": {},
      "phone": "string",
      "tags": "string",
      "totalActivities": 1,
      "type": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | object | Linked company summary. |
| `createdAt` | date | Creation timestamp. |
| `createdBy` | object | Creator summary. |
| `description` | string | Contact description. |
| `designation` | string | Job title. |
| `email` | string | Email address. |
| `firstName` | string | First name. |
| `id` | number | Contact ID. |
| `isDeleted` | boolean | Deletion flag. |
| `lastModifiedAt` | date | Last modification timestamp. |
| `lastModifiedBy` | object | Last modifier summary. |
| `lastName` | string | Last name. |
| `lastNoteAddedBy` | object | Last note author summary. |
| `mobile` | string | Mobile phone number. |
| `name` | string | Contact display name. |
| `openActivities` | number | Open activity count. |
| `openDealCount` | number | Open deal count. |
| `owner` | object | Owner summary. |
| `phone` | string | Primary phone number. |
| `tags` | string | Tags. |
| `totalActivities` | number | Total activity count. |
| `type` | string | Salesmate contact type. |
| `website` | string | Website. |

## Native endpoint

Through the native Salesmate API, this operation is `GET /contact/v4/:contactId` (base URL `https://apis.salesmate.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

