# ZAP POST: Get Rejected Records For Submission

Retrieves rejected records for a specific submission from ZAP POST.

```
POST https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/get-rejected-records-for-submission/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZAP POST `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/get-rejected-records-for-submission/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "submissionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/get-rejected-records-for-submission/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "submissionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `submissionId` | string | yes | The submission UUID to inspect rejected records for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignId": "string",
      "submissions": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | string | Campaign identifier for the rejected-record response. |
| `submissions` | object | Rejected-record payload grouped under submissions as returned by the API. |

## Native endpoint

Through the native ZAP POST API, this operation is `GET /api/v1/RejectedRecords/:submissionId` (base URL `https://api.zappost.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rejected-records-for-submission.md) for the provider-specific parameters and requirements.

