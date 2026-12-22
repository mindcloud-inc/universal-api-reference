# ACLU: Get Node By NID

Retrieves a Torture Database node by numeric ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/get-node-by-nid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ACLU `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/get-node-by-nid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nid": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/get-node-by-nid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nid": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nid` | number | yes | Numeric Drupal node ID (nid). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "field_doc_date": [
        {}
      ],
      "field_doc_description": [
        {}
      ],
      "field_doc_draft": [
        {}
      ],
      "field_doc_foia": [
        {}
      ],
      "field_doc_handwritten_text": [
        {}
      ],
      "field_doc_id": [
        {}
      ],
      "field_doc_pdf": [
        {}
      ],
      "field_doc_release_date": [
        {}
      ],
      "field_doc_text": [
        {}
      ],
      "nid": 1,
      "path": "string",
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `field_doc_date` | array<object> |  |
| `field_doc_description` | array<object> |  |
| `field_doc_draft` | array<object> |  |
| `field_doc_foia` | array<object> |  |
| `field_doc_handwritten_text` | array<object> |  |
| `field_doc_id` | array<object> |  |
| `field_doc_pdf` | array<object> |  |
| `field_doc_release_date` | array<object> |  |
| `field_doc_text` | array<object> |  |
| `nid` | number |  |
| `path` | string |  |
| `title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native ACLU API, this operation is `GET /fullnode/retrieve.json` (base URL `https://www.thetorturedatabase.org/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-node-by-nid.md) for the provider-specific parameters and requirements.

