# Universe: List Event Attendees

Retrieves attendees for a specific Universe event.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-attendees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-attendees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query ListEventAttendees($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    attendees {\n      nodes {\n        id\n        firstName\n        lastName\n        email\n        token\n        state\n        orderItem {\n          id\n          checkInState\n          qrCode\n        }\n      }\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-attendees/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query ListEventAttendees($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    attendees {\n      nodes {\n        id\n        firstName\n        lastName\n        email\n        token\n        state\n        orderItem {\n          id\n          checkInState\n          qrCode\n        }\n      }\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query or mutation document to execute. The default is an event attendees example for this action. Default: `query ListEventAttendees($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    attendees {\n      nodes {\n        id\n        firstName\n        lastName\n        email\n        token\n        state\n        orderItem {\n          id\n          checkInState\n          qrCode\n        }\n      }\n    }\n  }\n}`. |
| `variables` | object | no | Optional GraphQL variables as a JSON object string for the default attendees query. Default: `{"eventId":"EVENT_ID"}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-attendees.md) for the provider-specific parameters and requirements.

