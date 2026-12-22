# Handwrite: List Handwritings

Retrieves handwritings from Handwrite.

```
POST https://connect.mindcloud.co/v2/universal/apps/handwrite/actions/list-handwritings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Handwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handwrite/actions/list-handwritings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/handwrite/actions/list-handwritings/run', {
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
      "_id": "string",
      "name": "Ava Chen",
      "preview_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | Handwrite handwriting ID. |
| `name` | string | Handwriting display name. |
| `preview_url` | string | Preview image URL for the handwriting. |

## Native endpoint

Through the native Handwrite API, this operation is `GET /handwriting` (base URL `https://api.handwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-handwritings.md) for the provider-specific parameters and requirements.

