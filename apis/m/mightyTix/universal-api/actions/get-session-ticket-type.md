# Mighty Tix: Get Session Ticket Type

Retrieves a session ticket type from Mighty Tix.

```
POST https://connect.mindcloud.co/v2/universal/apps/mightyTix/actions/get-session-ticket-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mighty Tix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mightyTix/actions/get-session-ticket-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mightyTix/actions/get-session-ticket-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.id` | string | yes | Session ticket type ID from the Mighty Tix Admin GraphQL docs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bookingFee": 1,
      "capacity": 1,
      "countIssued": 1,
      "countPending": 1,
      "enabled": true,
      "price": 1,
      "sessionId": "string",
      "ticketTypeId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bookingFee` | number |  |
| `capacity` | number |  |
| `countIssued` | number |  |
| `countPending` | number |  |
| `enabled` | boolean |  |
| `price` | number |  |
| `sessionId` | string |  |
| `ticketTypeId` | string |  |

## Native endpoint

Through the native Mighty Tix API, this operation is `POST admin-api/graphql` (base URL `https://mindcloudmttix260403.mightytix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-session-ticket-type.md) for the provider-specific parameters and requirements.

