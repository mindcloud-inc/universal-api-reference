# Harbour: Create Document

Creates a new document in Harbour.

```
POST https://connect.mindcloud.co/v2/universal/apps/harbour/actions/create-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harbour `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harbour/actions/create-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "files[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harbour/actions/create-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "files[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Name of the document. |
| `files[]` | array<object> | yes | Initial file metadata array. Each entry should include at least name and type. |
| `created_by` | string | no | Optional Harbour user identifier to attribute document creation. |
| `state` | string | no | Optional initial document state. Harbour defaults to draft. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "document": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `document` | object |  |

## Native endpoint

Through the native Harbour API, this operation is `POST /documents` (base URL `https://api.myharbourshare.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-document.md) for the provider-specific parameters and requirements.

