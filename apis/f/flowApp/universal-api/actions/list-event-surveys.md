# Flow App: List Event Surveys



```
POST https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/list-event-surveys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flow App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/list-event-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/list-event-surveys/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionToken": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionToken` | string | yes | The event session token whose surveys you want to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "anonymous": true,
      "id": 1,
      "name": "Ava Chen",
      "resultDisplayOption": 1,
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `anonymous` | boolean | Whether survey answers are collected anonymously. |
| `id` | number | Survey ID used to fetch survey response reports for the session. |
| `name` | string | Survey name configured for the event session. |
| `resultDisplayOption` | number | Flow survey result display mode for the session. |
| `text` | string | Optional survey intro text returned by Flow. |

## Native endpoint

Through the native Flow App API, this operation is `GET /reports/events/sessions/surveys/:sessionToken` (base URL `https://prod.flowapp.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-surveys.md) for the provider-specific parameters and requirements.

