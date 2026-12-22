# LaunchNotes: Search Project



```
POST https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/search-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaunchNotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/search-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "searchTerm": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/search-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "searchTerm": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Project to search. |
| `searchTerm` | string | yes | Search term to match inside the project. |
| `limit` | number | no | Optional maximum number of results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "__typename": "Ava Chen",
      "content": "string",
      "email": "ava@example.com",
      "feedbackCount": 1,
      "headline": "string",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `__typename` | string | Search result object type. |
| `content` | string | Work item content when the result is a work item. |
| `email` | string | Subscriber email when the result is a subscriber. |
| `feedbackCount` | number | Feedback count when the result is an idea. |
| `headline` | string | Announcement headline when the result is an announcement. |
| `id` | string | Search result identifier. |

## Native endpoint

Through the native LaunchNotes API, this operation is `POST /graphql` (base URL `https://app.launchnotes.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-project.md) for the provider-specific parameters and requirements.

