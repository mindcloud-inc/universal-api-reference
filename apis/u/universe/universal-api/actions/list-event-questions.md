# Universe: List Event Questions

Retrieves attendee questions for a specific Universe event.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query ListEventQuestions($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    questions {\n      id\n      question\n      type\n      subType\n      required\n      included\n      multiple\n      hasOther\n      index\n      context\n      selectOptions\n      rateIds\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-questions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query ListEventQuestions($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    questions {\n      id\n      question\n      type\n      subType\n      required\n      included\n      multiple\n      hasOther\n      index\n      context\n      selectOptions\n      rateIds\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query document to execute for this action. Default: `query ListEventQuestions($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    questions {\n      id\n      question\n      type\n      subType\n      required\n      included\n      multiple\n      hasOther\n      index\n      context\n      selectOptions\n      rateIds\n    }\n  }\n}`. |
| `variables` | object | no | Optional GraphQL variables object for the event questions query. Default: `{"eventId":"69bc5bb99abe4b003ceea74f"}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-questions.md) for the provider-specific parameters and requirements.

