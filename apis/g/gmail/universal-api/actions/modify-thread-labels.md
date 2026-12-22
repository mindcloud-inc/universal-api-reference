# Google Mail: Modify Thread Labels

Updates labels on a Gmail thread.

```
POST https://connect.mindcloud.co/v2/universal/apps/gmail/actions/modify-thread-labels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gmail/actions/modify-thread-labels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "17c7f5f9f1d6c1a2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gmail/actions/modify-thread-labels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "17c7f5f9f1d6c1a2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Gmail thread ID to modify labels for. Example: `17c7f5f9f1d6c1a2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "historyId": "string",
      "id": "string",
      "snippet": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `historyId` | string |  |
| `id` | string |  |
| `snippet` | string |  |

## Native endpoint

Through the native Google Mail API, this operation is `POST /threads/:id/modify` (base URL `https://gmail.googleapis.com/gmail/v1/users/:userId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/modify-thread-labels.md) for the provider-specific parameters and requirements.

