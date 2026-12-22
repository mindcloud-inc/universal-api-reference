# DocuWriter.ai: Get Space Document



```
POST https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/get-space-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuWriter.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/get-space-document/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/get-space-document/run', {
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
| `space` | number | yes | ID of the Space to query. |
| `spaceMenuItem` | number | yes | ID of the document within the Space. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "isContentConvertedToBlock": true,
      "name": "Ava Chen",
      "parentId": 1,
      "spaceId": 1,
      "type": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Document content returned by DocuWriter. |
| `createdAt` | date | ISO-8601 timestamp when the document was created. |
| `id` | number | Document ID. |
| `isContentConvertedToBlock` | boolean | Whether the document content has been converted to blocks. |
| `name` | string | Document title. |
| `parentId` | number | Parent folder ID when nested. |
| `spaceId` | number | Containing Space ID. |
| `type` | number | Numeric document type returned by DocuWriter. |
| `updatedAt` | date | ISO-8601 timestamp when the document was last updated. |
| `url` | string | URL to view the document in DocuWriter. |

## Native endpoint

Through the native DocuWriter.ai API, this operation is `GET /api/spaces/{{space}}/documents/{{spaceMenuItem}}` (base URL `https://app.docuwriter.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-space-document.md) for the provider-specific parameters and requirements.

