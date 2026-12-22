# iubenda: List Documents

Retrieves documents from iubenda.

```
POST https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/list-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iubenda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/list-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of documents to return. Example: `25`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startingAfterIdentifier` | string | no | Cursor indicating after which identifier document results should be returned. Example: `privacy_policy_v1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "mime_type": "string",
      "name": "Ava Chen",
      "referenced": true,
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Unique document identifier. |
| `mime_type` | string | Document MIME type. |
| `name` | string | Document file name. |
| `referenced` | boolean | Whether the document is referenced by a legal notice or consent. |
| `timestamp` | string | Document upload timestamp. |

## Native endpoint

Through the native iubenda API, this operation is `GET /beta/documents` (base URL `https://consent.iubenda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-documents.md) for the provider-specific parameters and requirements.

