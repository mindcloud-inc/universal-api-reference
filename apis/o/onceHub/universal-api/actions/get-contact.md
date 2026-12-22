# OnceHub: Get Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/onceHub/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnceHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onceHub/actions/get-contact/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onceHub/actions/get-contact/run', {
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
| `id` | string | yes | The OnceHub contact identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bot": {},
      "city": {},
      "company": {},
      "companySize": {},
      "country": {},
      "creationTime": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "employees": {},
      "firstName": "Ava",
      "form": {},
      "hasConsent": true,
      "id": "string",
      "jobTitle": {},
      "lastInteractedTime": {},
      "lastName": {},
      "lastUpdatedTime": "2026-05-07T12:00:00.000Z",
      "mobilePhone": "string",
      "object": "string",
      "owner": "string",
      "phone": {},
      "postCode": {},
      "salutation": {},
      "state": {},
      "status": {},
      "streetAddress": {},
      "termsOfService": true,
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bot` | object |  |
| `city` | object |  |
| `company` | object |  |
| `companySize` | object |  |
| `country` | object |  |
| `creationTime` | date |  |
| `email` | string |  |
| `employees` | object |  |
| `firstName` | string |  |
| `form` | object |  |
| `hasConsent` | boolean |  |
| `id` | string |  |
| `jobTitle` | object |  |
| `lastInteractedTime` | object |  |
| `lastName` | object |  |
| `lastUpdatedTime` | date |  |
| `mobilePhone` | string |  |
| `object` | string |  |
| `owner` | string |  |
| `phone` | object |  |
| `postCode` | object |  |
| `salutation` | object |  |
| `state` | object |  |
| `status` | object |  |
| `streetAddress` | object |  |
| `termsOfService` | boolean |  |
| `timezone` | string |  |

## Native endpoint

Through the native OnceHub API, this operation is `GET /v2/contacts/:id` (base URL `https://api.oncehub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

