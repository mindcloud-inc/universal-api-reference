# Instafill: Get Zapier Hook Sample



```
POST https://connect.mindcloud.co/v2/universal/apps/instafill/actions/get-zapier-hook-sample/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instafill `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instafill/actions/get-zapier-hook-sample/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instafill/actions/get-zapier-hook-sample/run', {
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
| `eventType` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "converted_at": "string",
      "converted_pdf_url": "https://example.com",
      "form_id": "string",
      "job_id": "string",
      "review_url": "https://example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `converted_at` | string | Example conversion timestamp emitted by the Zapier sample webhook. |
| `converted_pdf_url` | string | Example converted PDF URL emitted by the Zapier sample webhook. |
| `form_id` | string | Example form identifier emitted by the Zapier sample webhook. |
| `job_id` | string | Example Instafill conversion job identifier emitted by the Zapier sample webhook. |
| `review_url` | string | Example review URL emitted by the Zapier sample webhook. |
| `status` | string | Example status value emitted by the Zapier sample webhook. |

## Native endpoint

Through the native Instafill API, this operation is `GET /v1/integrations/zapier/hooks/sample` (base URL `https://api.instafill.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-zapier-hook-sample.md) for the provider-specific parameters and requirements.

