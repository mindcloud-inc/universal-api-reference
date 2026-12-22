# Guestmeter: Get Guest

Retrieves guest details from Guestmeter.

```
POST https://connect.mindcloud.co/v2/universal/apps/guestmeter/actions/get-guest/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Guestmeter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/guestmeter/actions/get-guest/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guestId": "9d77b4cc-cdaa-4768-9aa9-94a0d772f222"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/guestmeter/actions/get-guest/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guestId": "9d77b4cc-cdaa-4768-9aa9-94a0d772f222"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `guestId` | string | yes | Guest ID in UUID format. Example: `9d77b4cc-cdaa-4768-9aa9-94a0d772f222`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clickedDate": "string",
      "contactInfo": "string",
      "contactType": "string",
      "countryCode": "string",
      "creationDate": "string",
      "feedback": "string",
      "guestID": "string",
      "guestName": "Ava Chen",
      "integrationID": "string",
      "languageCode": "string",
      "mainChannel": "string",
      "propertyName": "Ava Chen",
      "ratedDate": "string",
      "rating": "string",
      "ratingType": "string",
      "roomNumber": "string",
      "sentDate": "string",
      "status": "string",
      "statusDetail": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clickedDate` | string |  |
| `contactInfo` | string |  |
| `contactType` | string |  |
| `countryCode` | string |  |
| `creationDate` | string |  |
| `feedback` | string |  |
| `guestID` | string |  |
| `guestName` | string |  |
| `integrationID` | string |  |
| `languageCode` | string |  |
| `mainChannel` | string |  |
| `propertyName` | string |  |
| `ratedDate` | string |  |
| `rating` | string |  |
| `ratingType` | string |  |
| `roomNumber` | string |  |
| `sentDate` | string |  |
| `status` | string |  |
| `statusDetail` | string |  |

## Native endpoint

Through the native Guestmeter API, this operation is `GET /getGuest` (base URL `https://www.guestmeter.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-guest.md) for the provider-specific parameters and requirements.

