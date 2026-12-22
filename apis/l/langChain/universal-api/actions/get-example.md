# LangChain: Get Example



```
POST https://connect.mindcloud.co/v2/universal/apps/langChain/actions/get-example/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LangChain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langChain/actions/get-example/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "exampleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/langChain/actions/get-example/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "exampleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exampleId` | string | yes | Example identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachment_urls": {},
      "created_at": "2026-05-07T12:00:00.000Z",
      "dataset_id": "string",
      "id": "string",
      "inputs": {},
      "metadata": {},
      "modified_at": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "outputs": {},
      "source_run_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachment_urls` | object | Optional attachment URLs. |
| `created_at` | date | Creation timestamp. |
| `dataset_id` | string | Dataset UUID containing this example. |
| `id` | string | Example UUID. |
| `inputs` | object | Example input payload. |
| `metadata` | object | Example metadata. |
| `modified_at` | date | Last update timestamp. |
| `name` | string | Example display name. |
| `outputs` | object | Example output payload. |
| `source_run_id` | string | Optional source run UUID. |

## Native endpoint

Through the native LangChain API, this operation is `GET /api/v1/examples/:exampleId` (base URL `https://api.smith.langchain.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-example.md) for the provider-specific parameters and requirements.

