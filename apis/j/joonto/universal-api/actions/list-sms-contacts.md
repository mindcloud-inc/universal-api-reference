# Joonto: List SMS Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/joonto/actions/list-sms-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Joonto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joonto/actions/list-sms-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joonto/actions/list-sms-contacts/run', {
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
| `skip` | number | no |  |
| `take` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "billingCycle": "string",
      "companyName": "Ava Chen",
      "count": 1,
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "id": 1,
      "imageId": 1,
      "joontoPhone": "string",
      "joontoPhonePretty": "string",
      "locked": true,
      "name": "Ava Chen",
      "phone": "string",
      "phonePretty": "string",
      "phoneVerified": true,
      "plan": "string",
      "timeZone": "string",
      "timeZoneFriendly": "string",
      "timeZoneHours": 1,
      "timeZoneHoursAdd": 1,
      "userManagerStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `billingCycle` | string |  |
| `companyName` | string |  |
| `count` | number |  |
| `dateCreated` | date |  |
| `email` | string |  |
| `id` | number |  |
| `imageId` | number |  |
| `joontoPhone` | string |  |
| `joontoPhonePretty` | string |  |
| `locked` | boolean |  |
| `name` | string |  |
| `phone` | string |  |
| `phonePretty` | string |  |
| `phoneVerified` | boolean |  |
| `plan` | string |  |
| `timeZone` | string |  |
| `timeZoneFriendly` | string |  |
| `timeZoneHours` | number |  |
| `timeZoneHoursAdd` | number |  |
| `userManagerStatus` | string |  |

## Native endpoint

Through the native Joonto API, this operation is `POST /api/Users/GetSmsContacts` (base URL `https://api.joonto.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sms-contacts.md) for the provider-specific parameters and requirements.

