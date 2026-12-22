# HeyPoplar: Get Data Subject Request Status

Retrieves a data subject request status from HeyPoplar.

```
POST https://connect.mindcloud.co/v2/universal/apps/heyPoplar/actions/get-data-subject-request-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HeyPoplar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyPoplar/actions/get-data-subject-request-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subjectRequestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyPoplar/actions/get-data-subject-request-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subjectRequestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subjectRequestId` | string | yes | The subject_request_id returned by the create request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "controller_id": "string",
      "expected_completion_time": "string",
      "request_status": "string",
      "subject_request_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `controller_id` | string |  |
| `expected_completion_time` | string |  |
| `request_status` | string |  |
| `subject_request_id` | string |  |

## Native endpoint

Through the native HeyPoplar API, this operation is `GET /dsr/request/:subject_request_id` (base URL `https://api.heypoplar.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-subject-request-status.md) for the provider-specific parameters and requirements.

