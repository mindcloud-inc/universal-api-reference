# Appwrite: Upsert a document

Upserts a document in your Appwrite project.

```
POST https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/databases-upsert-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/databases-upsert-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string",
    "collectionId": "string",
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/databases-upsert-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string",
      "collectionId": "string",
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
| `databaseId` | string | yes | Database ID. |
| `permissions` | string | no | An array of permissions strings. By default, the current permissions are inherited. [Learn more about permissions](https://appwrite.io/docs/permissions). |
| `collectionId` | string | yes | Collection ID. |
| `documentId` | string | yes | Document ID. |
| `data` | object | no | Document data as JSON object. Include all required attributes of the document to be created or updated. |
| `permissions[]` | array<string> | no | An array of permissions strings. By default, the current permissions are inherited. [Learn more about permissions](https://appwrite.io/docs/permissions). |
| `transactionId` | string | no | Transaction ID for staging the operation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$collectionId": "string",
      "$createdAt": "string",
      "$databaseId": "string",
      "$id": "string",
      "$permissions": [
        "string"
      ],
      "$sequence": 1,
      "$updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$collectionId` | string | Collection ID. |
| `$createdAt` | string | Document creation date in ISO 8601 format. |
| `$databaseId` | string | Database ID. |
| `$id` | string | Document ID. |
| `$permissions` | array<string> | Document permissions. [Learn more about permissions](https://appwrite.io/docs/permissions). |
| `$sequence` | number | Document automatically incrementing ID. |
| `$updatedAt` | string | Document update date in ISO 8601 format. |

## Native endpoint

Through the native Appwrite API, this operation is `PUT /databases/{databaseId}/collections/{collectionId}/documents/{documentId}` (base URL `https://cloud.appwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/databases-upsert-document.md) for the provider-specific parameters and requirements.

