# Google Mail: Get Draft

Retrieves a Gmail draft.

```
POST https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-draft/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-draft/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "r-1845c1d2fa"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-draft/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "r-1845c1d2fa"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Draft ID to fetch. Example: `r-1845c1d2fa`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "message": {
        "id": "string",
        "labelIds": [
          "string"
        ],
        "threadId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `message.id` | string |  |
| `message.labelIds[]` | string |  |
| `message.threadId` | string |  |

## Native endpoint

Through the native Google Mail API, this operation is `GET /drafts/:id` (base URL `https://gmail.googleapis.com/gmail/v1/users/:userId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-draft.md) for the provider-specific parameters and requirements.

