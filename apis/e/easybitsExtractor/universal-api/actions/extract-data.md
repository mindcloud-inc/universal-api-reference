# easybits Extractor: Extract Data

Extracts structured data from documents in easybits Extractor.

```
POST https://connect.mindcloud.co/v2/universal/apps/easybitsExtractor/actions/extract-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a easybits Extractor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easybitsExtractor/actions/extract-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "files[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easybitsExtractor/actions/extract-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "files[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `files[]` | array<string> | yes | One or more document URLs or base64 data URLs to extract. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native easybits Extractor API returns.

## Native endpoint

Through the native easybits Extractor API, this operation is `POST /pipelines/:pipelineId` (base URL `https://extractor.easybits.tech/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-data.md) for the provider-specific parameters and requirements.

