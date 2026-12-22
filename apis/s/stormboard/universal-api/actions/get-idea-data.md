# Stormboard: Get Idea Data

Retrieves idea data from Stormboard.

```
POST https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/get-idea-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stormboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/get-idea-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ideaId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/get-idea-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ideaId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ideaId` | number | yes | Idea ID from a Stormboard idea record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "idea": {
        "color": "string",
        "comments": 1,
        "commentsUnread": 1,
        "data": {
          "fontSize": 1,
          "name": "Ava Chen",
          "text": "string",
          "url": "https://example.com"
        },
        "id": 1,
        "myvotes": 1,
        "shape": "string",
        "storm": {
          "id": 1,
          "title": "string"
        },
        "task": {
          "status": "string"
        },
        "type": "string",
        "uuid": "string",
        "votes": 1
      },
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `idea` | object |  |
| `idea.color` | string |  |
| `idea.comments` | number |  |
| `idea.commentsUnread` | number |  |
| `idea.data` | object |  |
| `idea.data.fontSize` | number |  |
| `idea.data.name` | string |  |
| `idea.data.text` | string |  |
| `idea.data.url` | string |  |
| `idea.id` | number |  |
| `idea.myvotes` | number |  |
| `idea.shape` | string |  |
| `idea.storm` | object |  |
| `idea.storm.id` | number |  |
| `idea.storm.title` | string |  |
| `idea.task` | object |  |
| `idea.task.status` | string |  |
| `idea.type` | string |  |
| `idea.uuid` | string |  |
| `idea.votes` | number |  |
| `status` | number |  |

## Native endpoint

Through the native Stormboard API, this operation is `GET /ideas/:idea_id` (base URL `https://api.stormboard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-idea-data.md) for the provider-specific parameters and requirements.

