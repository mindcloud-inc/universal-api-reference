# SharpAPI: Generate Related Job Positions

Creates related job positions in SharpAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/generate-related-job-positions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SharpAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/generate-related-job-positions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "Software Engineer"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/generate-related-job-positions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "Software Engineer"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | yes | Job position to generate related roles for. Example: `Software Engineer`. |
| `language` | string | no | Language for the related job positions output. Default: `English`. Example: `English`. |
| `maxQuantity` | number | no | Maximum number of related job positions to generate. Example: `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "job_id": "string",
      "status_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `job_id` | string | SharpAPI job identifier. |
| `status_url` | string | Job status URL returned by SharpAPI. |

## Native endpoint

Through the native SharpAPI API, this operation is `POST /hr/related_job_positions` (base URL `https://sharpapi.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-related-job-positions.md) for the provider-specific parameters and requirements.

