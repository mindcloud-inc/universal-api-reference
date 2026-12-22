# easybits Extractor: Verify Pipeline Connection

Verifies a pipeline connection in easybits Extractor.

```
POST https://connect.mindcloud.co/v2/universal/apps/easybitsExtractor/actions/verify-pipeline-connection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a easybits Extractor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easybitsExtractor/actions/verify-pipeline-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easybitsExtractor/actions/verify-pipeline-connection/run', {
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
      "ok": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ok` | boolean | True when the configured pipeline ID and API key are accepted by Easybits Extractor. |

## Native endpoint

Through the native easybits Extractor API, this operation is `GET /pipelines/:pipelineId/test` (base URL `https://extractor.easybits.tech/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-pipeline-connection.md) for the provider-specific parameters and requirements.

