# Docmosis: Get Upload Template Batch Status



```
POST https://connect.mindcloud.co/v2/universal/apps/docmosis/actions/get-upload-template-batch-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docmosis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docmosis/actions/get-upload-template-batch-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userJobId": "docmosis-s3-134628-b1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docmosis/actions/get-upload-template-batch-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userJobId": "docmosis-s3-134628-b1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userJobId` | string | yes | Batch upload job identifier returned by Upload Template Batch. Example: `docmosis-s3-134628-b1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobStatus": {},
      "longMsg": "string",
      "shortMsg": "string",
      "succeeded": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobStatus` | object | Job status details for the batch upload. |
| `longMsg` | string | Detailed status message from Docmosis. |
| `shortMsg` | string | Short status message from Docmosis. |
| `succeeded` | boolean | Whether the batch status request succeeded. |

## Native endpoint

Through the native Docmosis API, this operation is `POST /uploadTemplateBatchStatus` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-upload-template-batch-status.md) for the provider-specific parameters and requirements.

