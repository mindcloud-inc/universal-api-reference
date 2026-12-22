# Webex Interact: Retrieve shortlink

Retrieves a shortlink from Webex Interact.

```
POST https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-shortlink/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webex Interact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-shortlink/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkId": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-shortlink/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkId": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkId` | string | yes | Shortlink ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "link_id": "https://example.com",
      "short_link_url": "https://example.com",
      "tags": [
        "string"
      ],
      "target_url": "https://example.com",
      "title": "string",
      "track_clicks": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `link_id` | string |  |
| `short_link_url` | string |  |
| `tags` | array<string> |  |
| `target_url` | string |  |
| `title` | string |  |
| `track_clicks` | boolean |  |

## Native endpoint

Through the native Webex Interact API, this operation is `GET /assets/v1/shortlink/{linkId}` (base URL `https://api.webexinteract.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-shortlink.md) for the provider-specific parameters and requirements.

