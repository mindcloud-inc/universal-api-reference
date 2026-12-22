# LoopedIn: Get Roadmap Card

Retrieves a roadmap card from LoopedIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/get-roadmap-card/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoopedIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/get-roadmap-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/get-roadmap-card/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The LoopedIn roadmap card ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": "string",
      "archived": true,
      "column": {},
      "completed": true,
      "created": "string",
      "id": "string",
      "jira": "string",
      "objective": {},
      "plannedFor": "string",
      "public": true,
      "roadmap": "string",
      "summary": "string",
      "title": "string",
      "updated": "string",
      "votes": 1,
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | string |  |
| `archived` | boolean |  |
| `column` | object |  |
| `completed` | boolean |  |
| `created` | string |  |
| `id` | string |  |
| `jira` | string |  |
| `objective` | object |  |
| `plannedFor` | string |  |
| `public` | boolean |  |
| `roadmap` | string |  |
| `summary` | string |  |
| `title` | string |  |
| `updated` | string |  |
| `votes` | number |  |
| `workspace` | string |  |

## Native endpoint

Through the native LoopedIn API, this operation is `GET /roadmap-cards/:id` (base URL `https://api.loopedin.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-roadmap-card.md) for the provider-specific parameters and requirements.

