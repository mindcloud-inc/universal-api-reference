# Enrich.so: Find Phone Numbers in Batch

Creates a bulk phone lookup job in Enrich.so.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/find-phone-numbers-in-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/find-phone-numbers-in-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/find-phone-numbers-in-batch/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emails[]` | array<string> | no | Email addresses to use for bulk phone lookup. Provide at least one email address or LinkedIn URL. |
| `linkedins[]` | array<string> | no | LinkedIn profile URLs to use for bulk phone lookup. Provide at least one email address or LinkedIn URL. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookUrl` | string | no | Optional callback URL for batch completion. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "duplicatesRemoved": 1,
      "itemCount": 1,
      "jobId": "string",
      "originalCount": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duplicatesRemoved` | number | Number of duplicate items removed. |
| `itemCount` | number | Number of submitted items accepted. |
| `jobId` | string | Bulk phone lookup job identifier. |
| `originalCount` | number | Number of submitted items before deduplication. |
| `status` | string | Initial job status. |

## Native endpoint

Through the native Enrich.so API, this operation is `POST /reverse-lookup/phones/bulk` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-phone-numbers-in-batch.md) for the provider-specific parameters and requirements.

