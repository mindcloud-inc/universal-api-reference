# DocuPanda - Document Understanding: Add a Class

Creates a new class in DocuPanda.

```
POST https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/post-add-class/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuPanda - Document Understanding `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/post-add-class/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "className": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/post-add-class/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "className": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `className` | string | yes | Name of the class to be added. |
| `description` | string | no | Description of the class to be added. This will be used by the AI to classify documents. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "classId": "string",
      "className": "Ava Chen",
      "description": "string",
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classId` | string | Unique identifier of the classification object. |
| `className` | string | Name of the class. |
| `description` | string | Description of the class. |
| `timestamp` | string | Timestamp of the classification creation. |

## Native endpoint

Through the native DocuPanda - Document Understanding API, this operation is `POST /class` (base URL `https://app.docupipe.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/post-add-class.md) for the provider-specific parameters and requirements.

