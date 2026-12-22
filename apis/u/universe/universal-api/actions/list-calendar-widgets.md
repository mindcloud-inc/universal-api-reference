# Universe: List Calendar Widgets

Retrieves calendar widgets for a Universe host.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-calendar-widgets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-calendar-widgets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query GetCalendarWidgets($hostId: ID!, $startingDate: String!) {\n  calendarWidgets(hostId: $hostId, startingDate: $startingDate) {\n    id\n    title\n    hostId\n    timedEntry\n    soldOut\n    timezone\n    transactionCurrency\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-calendar-widgets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query GetCalendarWidgets($hostId: ID!, $startingDate: String!) {\n  calendarWidgets(hostId: $hostId, startingDate: $startingDate) {\n    id\n    title\n    hostId\n    timedEntry\n    soldOut\n    timezone\n    transactionCurrency\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query document to execute for this action. Default: `query GetCalendarWidgets($hostId: ID!, $startingDate: String!) {\n  calendarWidgets(hostId: $hostId, startingDate: $startingDate) {\n    id\n    title\n    hostId\n    timedEntry\n    soldOut\n    timezone\n    transactionCurrency\n  }\n}`. |
| `variables` | object | no | Optional GraphQL variables object for the calendar widgets query. Default: `{"hostId":"69bc5b60b86a1d003cef1424","startingDate":"2026-03-19"}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-calendar-widgets.md) for the provider-specific parameters and requirements.

