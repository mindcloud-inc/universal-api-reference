# Stability AI Universal API Examples

These examples use the MindCloud API key and Stability AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Fetch Async Generation Result

Retrieves an asynchronous generation result from Stability AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/fetch-async-generation-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "generation-result-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/fetch-async-generation-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "generation-result-id"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "finish_reason": "string",
      "id": "string",
      "image": "string",
      "seed": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Fetch Async Generation Result action reference](actions/fetch-async-generation-result.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/stabilityAI/latest/actions/fetch-async-generation-result).

## Conservative Upscale Image

Upscales an image in Stability AI with conservative mode.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/conservative-upscale-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "image": "string",
    "prompt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/conservative-upscale-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "image": "string",
      "prompt": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "finish_reason": "string",
      "image": "string",
      "seed": 1
    }
  ],
  "meta": {}
}
```

See the full [Conservative Upscale Image action reference](actions/conservative-upscale-image.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/stabilityAI/latest/actions/conservative-upscale-image).
