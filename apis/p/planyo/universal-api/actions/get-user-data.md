# Planyo: Get User Data

Retrieves user data from Planyo.

```
POST https://connect.mindcloud.co/v2/universal/apps/planyo/actions/get-user-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planyo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planyo/actions/get-user-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planyo/actions/get-user-data/run', {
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
| `userId` | number | no |  |
| `email` | string | no |  |
| `siteId` | number | no |  |
| `detailLevel` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "city": "string",
      "country": "string",
      "countryCode": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "ipAddress": "string",
      "isEmailVerified": true,
      "language": "string",
      "lastName": "Chen",
      "lastReservation": "string",
      "login": "string",
      "mobileNumber": "string",
      "phoneNumber": "string",
      "registrationTime": "string",
      "reservationCount": 1,
      "state": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `city` | string |  |
| `country` | string |  |
| `countryCode` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `ipAddress` | string |  |
| `isEmailVerified` | boolean |  |
| `language` | string |  |
| `lastName` | string |  |
| `lastReservation` | string |  |
| `login` | string |  |
| `mobileNumber` | string |  |
| `phoneNumber` | string |  |
| `registrationTime` | string |  |
| `reservationCount` | number |  |
| `state` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native Planyo API, this operation is `GET /` (base URL `https://www.planyo.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-data.md) for the provider-specific parameters and requirements.

