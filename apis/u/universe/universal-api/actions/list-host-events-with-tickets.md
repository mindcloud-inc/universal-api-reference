# Universe: List Host Events With Tickets

Retrieves ticketed events for a specified Universe host.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-host-events-with-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-host-events-with-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query ListHostEventsWithTickets($hostId: ID!) {\n  host(id: $hostId) {\n    id\n    name\n    eventsWithTickets {\n      nodes {\n        id\n        title\n        slug\n        state\n        url\n      }\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-host-events-with-tickets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query ListHostEventsWithTickets($hostId: ID!) {\n  host(id: $hostId) {\n    id\n    name\n    eventsWithTickets {\n      nodes {\n        id\n        title\n        slug\n        state\n        url\n      }\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query document to execute for this action. Default: `query ListHostEventsWithTickets($hostId: ID!) {\n  host(id: $hostId) {\n    id\n    name\n    eventsWithTickets {\n      nodes {\n        id\n        title\n        slug\n        state\n        url\n      }\n    }\n  }\n}`. |
| `variables` | object | no | Optional GraphQL variables object for the host events query. Default: `{"hostId":"69bc5b60b86a1d003cef1424"}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-host-events-with-tickets.md) for the provider-specific parameters and requirements.

