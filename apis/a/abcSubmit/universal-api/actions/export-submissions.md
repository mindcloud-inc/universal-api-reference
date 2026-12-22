# AbcSubmit: Export Submissions

Creates a submission export request for an AbcSubmit form.

```
POST https://connect.mindcloud.co/v2/universal/apps/abcSubmit/actions/export-submissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AbcSubmit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abcSubmit/actions/export-submissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "format": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abcSubmit/actions/export-submissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "format": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The ID of the form whose submissions you want to export. |
| `format` | string | yes | The export format: json, xls, or csv. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataFormat": "string",
      "formId": "string",
      "id": 1,
      "requestDate": "2026-05-07T12:00:00.000Z",
      "requestIp": "string",
      "status": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataFormat` | string |  |
| `formId` | string |  |
| `id` | number |  |
| `requestDate` | date |  |
| `requestIp` | string |  |
| `status` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native AbcSubmit API, this operation is `POST /api/v1/submissions/:form_id/export/:format` (base URL `https://www.abcsubmit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-submissions.md) for the provider-specific parameters and requirements.

