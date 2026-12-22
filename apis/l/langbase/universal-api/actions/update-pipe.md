# Langbase: Update Pipe



```
POST https://connect.mindcloud.co/v2/universal/apps/langbase/actions/update-pipe/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Langbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langbase/actions/update-pipe/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pipeName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/langbase/actions/update-pipe/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pipeName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pipeName` | string | yes | Pipe name to update. |
| `description` | string | no | Updated pipe description. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiKey": "string",
      "description": "string",
      "name": "Ava Chen",
      "ownerLogin": "string",
      "status": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiKey` | string |  |
| `description` | string |  |
| `name` | string |  |
| `ownerLogin` | string |  |
| `status` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Langbase API, this operation is `POST v1/pipes/:pipeName` (base URL `https://api.langbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-pipe.md) for the provider-specific parameters and requirements.

