# GatherUp: Send Customer Feedback Request

Creates a customer feedback request in GatherUp.

```
POST https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/send-customer-feedback-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GatherUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/send-customer-feedback-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/send-customer-feedback-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | Customer id. |
| `ratingRevision` | number | no | 1 will send rating revision instead of new feedback request. 0 will create new feedback request. Default value is 1. |
| `checkThreshold` | number | no | 1 will check if threshold is reached If yes then it throws error. Default value is 0. |
| `jobId` | string | no | Sets JobID for repeat feedback request. Replaces existing JobID if rating revision. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorCode": 1,
      "errorMessage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorCode` | number |  |
| `errorMessage` | string |  |

## Native endpoint

Through the native GatherUp API, this operation is `POST /customer/feedback/send` (base URL `https://app.gatherup.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-customer-feedback-request.md) for the provider-specific parameters and requirements.

