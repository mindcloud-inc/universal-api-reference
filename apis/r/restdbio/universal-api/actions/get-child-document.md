# Restdb.io: Get Child Document

Retrieves a child document from Restdb.io by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/restdbio/actions/get-child-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Restdb.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/restdbio/actions/get-child-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "childDocumentId": "string",
    "childField": "string",
    "collection": "string",
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/restdbio/actions/get-child-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "childDocumentId": "string",
      "childField": "string",
      "collection": "string",
      "documentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `childDocumentId` | string | yes | Restdb.io ObjectID of the child document. |
| `childField` | string | yes | Child field name on the parent document. |
| `collection` | string | yes | Collection name in the target Restdb.io database. |
| `documentId` | string | yes | Restdb.io ObjectID of the parent document. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Restdb.io API returns.

## Native endpoint

Through the native Restdb.io API, this operation is `GET /rest/:collection/:documentId/:childField/:childDocumentId` (base URL `https://mindcloudstage0-7934.restdb.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-child-document.md) for the provider-specific parameters and requirements.

