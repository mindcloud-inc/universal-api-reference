# MoreApp: Get Submission

Retrieves a submission from MoreApp.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/get-submission/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoreApp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/get-submission/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "209321",
    "submissionId": "000000000000000000000000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/get-submission/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "209321",
      "submissionId": "000000000000000000000000"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | MoreApp customer identifier. Default: `209321`. |
| `submissionId` | string | yes | MoreApp submission identifier. Default: `000000000000000000000000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "details": {},
      "message": "string",
      "scope": "string",
      "status": 1,
      "traceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details` | object | Additional provider error details when present. |
| `message` | string | Provider message describing the submission lookup result. |
| `scope` | string | MoreApp error scope for the submission response. |
| `status` | number | HTTP-style provider status returned when the submission id is not found. |
| `traceId` | string | MoreApp trace identifier for support and debugging. |

## Native endpoint

Through the native MoreApp API, this operation is `GET /api/v1.0/customers/{{customerId}}/submissions/{{submissionId}}` (base URL `https://api.moreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-submission.md) for the provider-specific parameters and requirements.

