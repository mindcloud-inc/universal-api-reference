# Langbase: Create Pipe



```
POST https://connect.mindcloud.co/v2/universal/apps/langbase/actions/create-pipe/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Langbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langbase/actions/create-pipe/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/langbase/actions/create-pipe/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Unique pipe name. |
| `upsert` | boolean | no | When true, Langbase updates the pipe if the name already exists instead of failing. |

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

Through the native Langbase API, this operation is `POST v1/pipes` (base URL `https://api.langbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-pipe.md) for the provider-specific parameters and requirements.

