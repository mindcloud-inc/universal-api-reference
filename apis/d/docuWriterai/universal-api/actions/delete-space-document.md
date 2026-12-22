# DocuWriter.ai: Delete Space Document



```
POST https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/delete-space-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuWriter.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/delete-space-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "space": 1,
    "spaceMenuItem": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/delete-space-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "space": 1,
      "spaceMenuItem": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `space` | number | yes | ID of the Space. |
| `spaceMenuItem` | number | yes | ID of the Space document to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deletedDocumentId": 1,
      "deletedDocumentName": "Ava Chen",
      "spaceId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deletedDocumentId` | number | ID of the document that was deleted. |
| `deletedDocumentName` | string | Name of the document that was deleted. |
| `spaceId` | number | ID of the space that contained the deleted document. |

## Native endpoint

Through the native DocuWriter.ai API, this operation is `DELETE /api/spaces/{{space}}/documents/{{spaceMenuItem}}` (base URL `https://app.docuwriter.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-space-document.md) for the provider-specific parameters and requirements.

