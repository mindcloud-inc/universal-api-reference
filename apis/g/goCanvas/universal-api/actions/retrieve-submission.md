# GoCanvas: Retrieve Submission



```
POST https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/retrieve-submission/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoCanvas `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/retrieve-submission/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/retrieve-submission/run', {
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
| `submissionId` | string | yes | Numeric submission ID or submission GUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientGuid": "string",
      "createdAt": "string",
      "departmentId": 1,
      "deviceGuid": "string",
      "formId": 1,
      "id": 1,
      "revisedAt": "string",
      "revision": true,
      "status": "string",
      "submissionName": "Ava Chen",
      "submissionNumber": "string",
      "type": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientGuid` | string |  |
| `createdAt` | string |  |
| `departmentId` | number |  |
| `deviceGuid` | string |  |
| `formId` | number |  |
| `id` | number |  |
| `revisedAt` | string |  |
| `revision` | boolean |  |
| `status` | string |  |
| `submissionName` | string |  |
| `submissionNumber` | string |  |
| `type` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native GoCanvas API, this operation is `GET /submissions/:submissionId` (base URL `https://www.gocanvas.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-submission.md) for the provider-specific parameters and requirements.

