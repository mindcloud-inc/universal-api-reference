# Allscreenshots: Get Screenshot Job Output Result

Retrieves a specific output from an async screenshot job in Allscreenshots.

```
POST https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/get-screenshot-job-output-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Allscreenshots `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/get-screenshot-job-output-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "job_id": "string",
    "output_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/get-screenshot-job-output-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "job_id": "string",
      "output_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `job_id` | string | yes | The async screenshot job whose specific output you want to download. |
| `output_id` | string | yes | The output identifier from a multi-output job result. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentType": "string",
      "data": "string",
      "encoding": "string",
      "size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string |  |
| `data` | string |  |
| `encoding` | string |  |
| `size` | number |  |

## Native endpoint

Through the native Allscreenshots API, this operation is `GET /v1/screenshots/jobs/:jobId/result/:outputId` (base URL `https://api.allscreenshots.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-screenshot-job-output-result.md) for the provider-specific parameters and requirements.

