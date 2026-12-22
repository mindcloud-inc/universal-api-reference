# Metance: Get Topics

Retrieves topics from the current Metance workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-topics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metance `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-topics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-topics/run', {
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
      "contentsCount": 1,
      "description": "string",
      "followed": true,
      "id": 1,
      "important": true,
      "name": "Ava Chen",
      "topicId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentsCount` | number | Related contents count |
| `description` | string | Topic description |
| `followed` | boolean | Whether the current member follows the topic |
| `id` | number | Topic ID |
| `important` | boolean | Important topic flag |
| `name` | string | Topic name |
| `topicId` | number | Topic identifier |

## Native endpoint

Through the native Metance API, this operation is `GET /topics` (base URL `https://api.metance.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-topics.md) for the provider-specific parameters and requirements.

