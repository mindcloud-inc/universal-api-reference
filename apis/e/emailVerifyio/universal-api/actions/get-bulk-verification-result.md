# EmailVerify.io: Get Bulk Verification Result

Retrieves a bulk verification task result from EmailVerify.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/emailVerifyio/actions/get-bulk-verification-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EmailVerify.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailVerifyio/actions/get-bulk-verification-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailVerifyio/actions/get-bulk-verification-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | Bulk verification task identifier returned when the task was created. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countChecked": 1,
      "countTotal": 1,
      "name": "Ava Chen",
      "progressPercentage": 1,
      "results": {
        "emailBatch": [
          {
            "address": "ava@example.com",
            "status": "ava@example.com",
            "subStatus": "ava@example.com"
          }
        ]
      },
      "status": "string",
      "taskId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countChecked` | number | How many emails have been checked. |
| `countTotal` | number | How many emails are in the task. |
| `name` | string | Bulk task title. |
| `progressPercentage` | number | Bulk task completion percentage. |
| `results.emailBatch[].address` | string | Email address included in the batch result. |
| `results.emailBatch[].status` | string | Verification status for that email address. |
| `results.emailBatch[].subStatus` | string | Detailed verification sub-status for that email address. |
| `status` | string | Current bulk task status. |
| `taskId` | number | Bulk verification task identifier. |

## Native endpoint

Through the native EmailVerify.io API, this operation is `GET /get-result-bulk-verification-task/` (base URL `https://app.emailverify.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-verification-result.md) for the provider-specific parameters and requirements.

