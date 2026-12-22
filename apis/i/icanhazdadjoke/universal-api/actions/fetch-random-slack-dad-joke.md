# icanhazdadjoke: Fetch Random Slack Dad Joke

Retrieves a random dad joke from icanhazdadjoke formatted for Slack.

```
POST https://connect.mindcloud.co/v2/universal/apps/icanhazdadjoke/actions/fetch-random-slack-dad-joke/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a icanhazdadjoke `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/icanhazdadjoke/actions/fetch-random-slack-dad-joke/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/icanhazdadjoke/actions/fetch-random-slack-dad-joke/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "response_type": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | array<object> | Slack attachment payloads containing the joke text and fallback. |
| `response_type` | string | Slack response visibility type. |
| `username` | string | Slack message username. |

## Native endpoint

Through the native icanhazdadjoke API, this operation is `GET /slack` (base URL `https://icanhazdadjoke.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-random-slack-dad-joke.md) for the provider-specific parameters and requirements.

