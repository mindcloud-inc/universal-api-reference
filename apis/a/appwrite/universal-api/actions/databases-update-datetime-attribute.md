# Appwrite: Update datetime attribute

Updates the datetime attribute in your Appwrite project.

```
POST https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/databases-update-datetime-attribute/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/databases-update-datetime-attribute/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string",
    "collectionId": "string",
    "key": "string",
    "required": true,
    "default": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/databases-update-datetime-attribute/run', {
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
      "key": "string",
      "required": true,
      "default": "string"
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
| `collectionId` | string | yes | Collection ID. |
| `key` | string | yes | Attribute Key. |
| `required` | boolean | yes | Is attribute required? |
| `default` | string | yes | Default value for attribute when not provided. Cannot be set when attribute is required. |
| `newKey` | string | no | New attribute key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$createdAt": "string",
      "$updatedAt": "string",
      "array": true,
      "default": "string",
      "error": "string",
      "format": "string",
      "key": "string",
      "required": true,
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$createdAt` | string | Attribute creation date in ISO 8601 format. |
| `$updatedAt` | string | Attribute update date in ISO 8601 format. |
| `array` | boolean | Is attribute an array? |
| `default` | string | Default value for attribute when not provided. Only null is optional |
| `error` | string | Error message. Displays error generated on failure of creating or deleting an attribute. |
| `format` | string | ISO 8601 format. |
| `key` | string | Attribute Key. |
| `required` | boolean | Is attribute required? |
| `status` | string | Attribute status. Possible values: `available`, `processing`, `deleting`, `stuck`, or `failed` |
| `type` | string | Attribute type. |

## Native endpoint

Through the native Appwrite API, this operation is `PATCH /databases/{databaseId}/collections/{collectionId}/attributes/datetime/{key}` (base URL `https://cloud.appwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/databases-update-datetime-attribute.md) for the provider-specific parameters and requirements.

