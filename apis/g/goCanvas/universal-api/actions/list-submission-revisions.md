# GoCanvas: List Submission Revisions



```
POST https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/list-submission-revisions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoCanvas `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/list-submission-revisions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "submissionId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/list-submission-revisions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "submissionId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `submissionId` | number | yes | The ID of the submission. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "entryId": 1,
      "id": 1,
      "newData": "string",
      "previousData": "string",
      "revisionNumber": 1,
      "type": "string",
      "userEmail": "ava@example.com",
      "userId": 1,
      "valueId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `entryId` | number |  |
| `id` | number |  |
| `newData` | string |  |
| `previousData` | string |  |
| `revisionNumber` | number |  |
| `type` | string |  |
| `userEmail` | string |  |
| `userId` | number |  |
| `valueId` | number |  |

## Native endpoint

Through the native GoCanvas API, this operation is `GET /submissions/:submissionId/revisions` (base URL `https://www.gocanvas.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-submission-revisions.md) for the provider-specific parameters and requirements.

