# Expiration Reminder: Update Contacts in Expiration Item

Updates contacts on an expiration item in Expiration Reminder.

```
POST https://connect.mindcloud.co/v2/universal/apps/expirationReminder/actions/update-contacts-in-expiration-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Expiration Reminder `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expirationReminder/actions/update-contacts-in-expiration-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expirationReminder/actions/update-contacts-in-expiration-item/run', {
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
      "assignedTo": {},
      "attachments": [
        {}
      ],
      "category": {},
      "categoryName": "Ava Chen",
      "contactId": "string",
      "contacts": [
        {}
      ],
      "customFields": [
        {}
      ],
      "details": "string",
      "expirationDate": "string",
      "id": "string",
      "isActive": true,
      "locations": [
        {}
      ],
      "modified": "string",
      "name": "Ava Chen",
      "status": "string",
      "statusId": 1,
      "tags": [
        {}
      ],
      "teamId": "string",
      "timeOfDay": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedTo` | object |  |
| `attachments` | array<object> |  |
| `category` | object |  |
| `categoryName` | string |  |
| `contactId` | string |  |
| `contacts` | array<object> |  |
| `customFields` | array<object> |  |
| `details` | string |  |
| `expirationDate` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `locations` | array<object> |  |
| `modified` | string |  |
| `name` | string |  |
| `status` | string |  |
| `statusId` | number |  |
| `tags` | array<object> |  |
| `teamId` | string |  |
| `timeOfDay` | string |  |

## Native endpoint

Through the native Expiration Reminder API, this operation is `POST /v1/expirationitems/:id/contacts` (base URL `https://api.expirationreminder.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contacts-in-expiration-item.md) for the provider-specific parameters and requirements.

