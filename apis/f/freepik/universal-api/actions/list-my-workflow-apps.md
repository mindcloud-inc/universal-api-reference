# Freepik: List My Workflow Apps



```
POST https://connect.mindcloud.co/v2/universal/apps/freepik/actions/list-my-workflow-apps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freepik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freepik/actions/list-my-workflow-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freepik/actions/list-my-workflow-apps/run', {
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
      "description": "string",
      "name": "Ava Chen",
      "sqid": "string",
      "thumbnail_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Workflow app description. |
| `name` | string | Workflow app name. |
| `sqid` | string | Workflow app identifier. |
| `thumbnail_url` | string | Thumbnail URL. |

## Native endpoint

Through the native Freepik API, this operation is `GET /v1/ai/me/apps` (base URL `https://api.freepik.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-my-workflow-apps.md) for the provider-specific parameters and requirements.

