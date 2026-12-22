# Ayrshare: List Platform Post History

Retrieves post history for a platform from Ayrshare.

```
POST https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/list-platform-post-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ayrshare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/list-platform-post-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "platform": "bluesky"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/list-platform-post-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "platform": "bluesky"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `platform` | string | yes | Social network platform, such as instagram, facebook, twitter, linkedin, or youtube. One of: `bluesky`, `facebook`, `gmb`, `instagram`, `linkedin`, `pinterest`, `reddit`, `snapchat`, `telegram`, `threads`, `tiktok`, `twitter`, `youtube`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "history": [
        {}
      ],
      "message": "string",
      "next": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `history` | array<object> | Platform post history records. |
| `message` | string | Status or error message. |
| `next` | string | Pagination token for the next page when returned. |
| `status` | string | Response status. |

## Native endpoint

Through the native Ayrshare API, this operation is `GET /history/:platform` (base URL `https://api.ayrshare.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-platform-post-history.md) for the provider-specific parameters and requirements.

