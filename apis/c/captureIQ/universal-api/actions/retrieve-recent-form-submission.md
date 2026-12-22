# CaptureIQ: Retrieve Recent Form Submission

Retrieves a recent form submission from CaptureIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/captureIQ/actions/retrieve-recent-form-submission/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CaptureIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/captureIQ/actions/retrieve-recent-form-submission/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "68aec99d31016ef98d09fae3",
    "formId": "8feddac1-6f57-4c83-96ad-5767af6d2a4f"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/captureIQ/actions/retrieve-recent-form-submission/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "68aec99d31016ef98d09fae3",
      "formId": "8feddac1-6f57-4c83-96ad-5767af6d2a4f"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | The ID of the workspace containing the form. Example: `68aec99d31016ef98d09fae3`. |
| `formId` | string | yes | The ID of the form to retrieve submissions from. Example: `8feddac1-6f57-4c83-96ad-5767af6d2a4f`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CaptureIQ API returns.

## Native endpoint

Through the native CaptureIQ API, this operation is `GET /ciq/recent-submission/v1` (base URL `https://www.app.captureiq.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-recent-form-submission.md) for the provider-specific parameters and requirements.

