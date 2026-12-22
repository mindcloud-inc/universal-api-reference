# Jetbuilt: Get Client

Get a Client

```
POST https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jetbuilt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Client Id |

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

Through the native Jetbuilt API, this operation is `GET clients/:id` (base URL `https://app.jetbuilt.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client.md) for the provider-specific parameters and requirements.

