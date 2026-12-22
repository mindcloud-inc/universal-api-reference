# Optimizely: Get Subject Access Request

Retrieves a subject access request from Optimizely.

```
POST https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-subject-access-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Optimizely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-subject-access-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-subject-access-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | The subject access request id. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "completedAtTime": "string",
      "dataType": "string",
      "expiredAtTime": "string",
      "id": 1,
      "identifier": "string",
      "identifierType": "string",
      "requestedAtTime": "string",
      "requestType": "string",
      "slaDeadlineTime": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `completedAtTime` | string |  |
| `dataType` | string |  |
| `expiredAtTime` | string |  |
| `id` | number |  |
| `identifier` | string |  |
| `identifierType` | string |  |
| `requestedAtTime` | string |  |
| `requestType` | string |  |
| `slaDeadlineTime` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Optimizely API, this operation is `GET /subject-access-requests/{requestId}` (base URL `https://api.optimizely.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subject-access-request.md) for the provider-specific parameters and requirements.

