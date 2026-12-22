# Universe: Get Event

Retrieves a specific event from Universe.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query GetEvent($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    slug\n    state\n    url\n    updatedAt\n    host {\n      id\n      name\n      slug\n    }\n    rates {\n      nodes {\n        id\n        name\n        state\n        price\n      }\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query GetEvent($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    slug\n    state\n    url\n    updatedAt\n    host {\n      id\n      name\n      slug\n    }\n    rates {\n      nodes {\n        id\n        name\n        state\n        price\n      }\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query or mutation document to execute. The default is an event detail example for this action. Default: `query GetEvent($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    slug\n    state\n    url\n    updatedAt\n    host {\n      id\n      name\n      slug\n    }\n    rates {\n      nodes {\n        id\n        name\n        state\n        price\n      }\n    }\n  }\n}`. |
| `variables` | object | no | Optional GraphQL variables as a JSON object string for the default event query. Default: `{"eventId":"EVENT_ID"}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

