# Jetbuilt: Get User

Get an User by id

```
POST https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jetbuilt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-user/run', {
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
| `id` | string | no | User Id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "city": {},
      "companyName": "Ava Chen",
      "country": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "delinquent": true,
      "id": 1,
      "paymentSchedule": {},
      "primaryContactEmail": {},
      "primaryContactFirstName": {},
      "primaryContactLastName": {},
      "primaryContactPhoneNumber1": {},
      "primaryContactPhoneNumber2": {},
      "primaryContactTitle": {},
      "state": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "zipcode": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `city` | object |  |
| `companyName` | string |  |
| `country` | object |  |
| `createdAt` | date |  |
| `delinquent` | boolean |  |
| `id` | number |  |
| `paymentSchedule` | object |  |
| `primaryContactEmail` | object |  |
| `primaryContactFirstName` | object |  |
| `primaryContactLastName` | object |  |
| `primaryContactPhoneNumber1` | object |  |
| `primaryContactPhoneNumber2` | object |  |
| `primaryContactTitle` | object |  |
| `state` | object |  |
| `updatedAt` | date |  |
| `zipcode` | object |  |

## Native endpoint

Through the native Jetbuilt API, this operation is `GET users/[:id]` (base URL `https://app.jetbuilt.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

