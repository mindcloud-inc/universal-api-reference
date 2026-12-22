# MessageBird: List Participant Conversations by Identifier



```
POST https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/list-participant-conversations-by-identifier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MessageBird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/list-participant-conversations-by-identifier/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "identifierKey": "string",
    "identifierValue": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/list-participant-conversations-by-identifier/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "identifierKey": "string",
      "identifierValue": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | The Bird workspace ID that owns the participant. |
| `identifierKey` | string | yes | The participant identifier key, such as emailaddress or phonenumber. |
| `identifierValue` | string | yes | The participant identifier value to match. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextPageToken": "string",
      "results": [
        {}
      ],
      "total": 1,
      "totalType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextPageToken` | string | The token that can be passed as pageToken in URL to retrieve the next set of results. If missing, no more results to display. |
| `results` | array<object> | List of conversations. |
| `total` | number |  |
| `totalType` | string |  |

## Native endpoint

Through the native MessageBird API, this operation is `GET /workspaces/:workspaceId/participants/:identifierKey/:identifierValue/conversations` (base URL `https://api.bird.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-participant-conversations-by-identifier.md) for the provider-specific parameters and requirements.

