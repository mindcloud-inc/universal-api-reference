# Youform: Set Submission Refill Link

Enables or disables a submission refill link in Youform.

```
POST https://connect.mindcloud.co/v2/universal/apps/youform/actions/set-submission-refill-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Youform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youform/actions/set-submission-refill-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "submissionId": 1,
    "enable": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/youform/actions/set-submission-refill-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "submissionId": 1,
      "enable": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `submissionId` | number | yes | Numeric ID of the submission whose refill link you want to enable or disable. |
| `enable` | boolean | yes | Set to true to enable the refill link or false to disable it. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Youform API returns.

## Native endpoint

Through the native Youform API, this operation is `POST /submissions/:submissionId/refill-link` (base URL `https://app.youform.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-submission-refill-link.md) for the provider-specific parameters and requirements.

