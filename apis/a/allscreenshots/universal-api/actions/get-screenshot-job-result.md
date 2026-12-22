# Allscreenshots: Get Screenshot Job Result

Retrieves the completed result of an async screenshot job in Allscreenshots.

```
POST https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/get-screenshot-job-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Allscreenshots `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/get-screenshot-job-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "job_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/get-screenshot-job-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "job_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `job_id` | string | yes | The async screenshot job whose result you want to download. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cached": true,
      "contentType": "string",
      "data": "string",
      "encoding": "string",
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "format": "string",
      "height": 1,
      "renderTimeMs": 1,
      "size": 1,
      "storageUrl": "https://example.com",
      "url": "https://example.com",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cached` | boolean |  |
| `contentType` | string |  |
| `data` | string |  |
| `encoding` | string |  |
| `expiresAt` | date |  |
| `format` | string |  |
| `height` | number |  |
| `renderTimeMs` | number |  |
| `size` | number |  |
| `storageUrl` | string |  |
| `url` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Allscreenshots API, this operation is `GET /v1/screenshots/jobs/:jobId/result` (base URL `https://api.allscreenshots.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-screenshot-job-result.md) for the provider-specific parameters and requirements.

