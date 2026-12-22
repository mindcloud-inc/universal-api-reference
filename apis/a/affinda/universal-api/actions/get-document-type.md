# Affinda: Get a document type

Retrieves a specific document type from Affinda.

```
POST https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-document-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Affinda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-document-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-document-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Document type identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "identifier": "string",
      "ingest_email": "ava@example.com",
      "name": "Ava Chen",
      "organization": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `identifier` | string |  |
| `ingest_email` | string |  |
| `name` | string |  |
| `organization` | string |  |

## Native endpoint

Through the native Affinda API, this operation is `GET /v3/document_types/:identifier` (base URL `https://api.us1.affinda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-type.md) for the provider-specific parameters and requirements.

