# GoCanvas: Replace Submission



```
POST https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/replace-submission/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoCanvas `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/replace-submission/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "submissionId": "string",
    "responses[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/replace-submission/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "submissionId": "string",
      "responses[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `submissionId` | string | yes | Numeric ID or mobile GUID of the submission. |
| `responses[]` | array<object> | yes | Complete response set. All existing responses omitted from this array will be deleted; an explicit empty array deletes all responses. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `submission` | object | no | Submission identification object; documentation conflicts with URL-only examples. |
| `submission.id` | number | no | Numeric submission ID; request table marks this required despite URL-only examples. |
| `editGuid` | string | no | Reuse the same nonempty GUID on retries of one edit to avoid applying it twice. |
| `finalize` | boolean | no | True finalizes; false re-saves the draft. GoCanvas defaults to true. |
| `lastSheetId` | number | no | Draft resume point, stored when re-saving. |
| `nextAssignedWorkflowUserId` | number | no | User to assign; null or empty unassigns to the pool. |
| `workflow` | object | no | Workflow handoff to advance, reject, or complete. |
| `workflow.handoffId` | number | no | Handoff step; null or -1 completes the workflow. |
| `workflow.handoffUserId` | number | no | User to hand off to. |
| `workflow.handoffEmail` | string | no | Email to hand off to, alternative to Handoff User ID. |
| `workflow.handoffRejected` | boolean | no | Reject the current handoff when true. |
| `workflow.handoffRejectedNote` | string | no | Reason for rejection. |
| `responses[].valueId` | number | no | ID of an existing submission value. |
| `responses[].entryId` | number | no | Form entry ID for a new response when no value exists. |
| `responses[].value` | string | no | Text data for the response. |
| `responses[].updated` | boolean | no | Set false to preserve an unchanged existing value, including its media. A Value ID alone can clear it. Requires Value ID; do not combine with value or delete. |
| `responses[].displayed` | boolean | no | Whether the value is shown on mobile. |
| `responses[].delete` | boolean | no | Remove this response when true. |
| `responses[].multiKey` | string | no | Looped value reference; required for looped forms. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GoCanvas API returns.

## Native endpoint

Through the native GoCanvas API, this operation is `PUT /submissions/:submissionId` (base URL `https://www.gocanvas.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-submission.md) for the provider-specific parameters and requirements.

