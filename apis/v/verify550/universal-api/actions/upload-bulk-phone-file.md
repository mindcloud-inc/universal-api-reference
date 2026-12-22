# Verify550: Upload Bulk Phone File

Uploads a bulk phone file to Verify550.

```
POST https://connect.mindcloud.co/v2/universal/apps/verify550/actions/upload-bulk-phone-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verify550 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verify550/actions/upload-bulk-phone-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filename": "Ava Chen",
    "file_contents": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verify550/actions/upload-bulk-phone-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filename": "Ava Chen",
      "file_contents": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filename` | string | yes | Name to assign to the uploaded bulk phone file. |
| `file_contents` | file | yes | CSV or text file containing phone numbers for bulk validation. |
| `column` | string | no | Optional source column name when the uploaded file has multiple phone columns. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filename": "Ava Chen",
      "id": 1,
      "jobId": 1,
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filename` | string |  |
| `id` | number |  |
| `jobId` | number |  |
| `message` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Verify550 API, this operation is `POST /bulkPhoneList` (base URL `https://app.verify550.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-bulk-phone-file.md) for the provider-specific parameters and requirements.

