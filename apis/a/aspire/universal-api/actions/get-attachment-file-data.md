# Aspire: Get Attachment File Data

Retrieve a list of information related to an attached file, including the File Data encoded as a base 64 string.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/get-attachment-file-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/get-attachment-file-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "$filter": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/get-attachment-file-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "$filter": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `$filter` | string | yes | This argument requires this filter(without quotes): "AttachmentID eq ID" where ID is the number of the attachment |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachmentID": 1,
      "attachmentTypeID": 1,
      "attachToInvoice": true,
      "fileData": "string",
      "fileName": "Ava Chen",
      "objectCode": {},
      "objectId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachmentID` | number |  |
| `attachmentTypeID` | number |  |
| `attachToInvoice` | boolean |  |
| `fileData` | string |  |
| `fileName` | string |  |
| `objectCode` | object |  |
| `objectId` | number |  |

## Native endpoint

Through the native Aspire API, this operation is `GET Attachments/AttachmentFileData` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-attachment-file-data.md) for the provider-specific parameters and requirements.

