# FillFaster: Get Submission Status

Retrieves submission status from FillFaster by submission ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/fillFaster/actions/get-submission-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FillFaster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fillFaster/actions/get-submission-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fillFaster/actions/get-submission-status/run', {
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
| `submissionId` | string | yes | FillFaster submission identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "formId": "string",
      "lastActionTimestamp": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "submissionFileLink": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formId` | string | FillFaster form identifier. |
| `lastActionTimestamp` | date | Timestamp of the last recorded submission action. |
| `status` | string | Submission lifecycle status. |
| `submissionFileLink` | string | Public PDF file link when the submission is complete. |

## Native endpoint

Through the native FillFaster API, this operation is `GET /v1/getSubmissionStatus/:submissionId` (base URL `https://api.fillfaster.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-submission-status.md) for the provider-specific parameters and requirements.

