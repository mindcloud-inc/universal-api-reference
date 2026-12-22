# SigningHub: List Document Fields

Retrieves document fields from SigningHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/list-document-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigningHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/list-document-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": 1,
    "packageId": 1,
    "pageNo": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/list-document-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": 1,
      "packageId": 1,
      "pageNo": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | number | yes | The ID of the document whose fields are requested. |
| `packageId` | number | yes | The ID of the package to which the document belongs. |
| `pageNo` | number | yes | Page number of the document whose fields are requested. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachment": [
        {}
      ],
      "checkbox": [
        {}
      ],
      "comment": [
        {}
      ],
      "dropdown": [
        {}
      ],
      "signature": [
        {}
      ],
      "text": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachment` | array<object> |  |
| `checkbox` | array<object> |  |
| `comment` | array<object> |  |
| `dropdown` | array<object> |  |
| `signature` | array<object> |  |
| `text` | array<object> |  |

## Native endpoint

Through the native SigningHub API, this operation is `GET /v4/packages/:packageId/documents/:documentId/fields/:pageNo` (base URL `https://api.signinghub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-document-fields.md) for the provider-specific parameters and requirements.

