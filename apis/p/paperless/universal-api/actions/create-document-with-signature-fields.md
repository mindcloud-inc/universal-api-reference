# Paperless: Create Document With Signature Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/paperless/actions/create-document-with-signature-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paperless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperless/actions/create-document-with-signature-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1,
    "pdf": "string",
    "name": "Ava Chen",
    "participants": {},
    "blocks": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paperless/actions/create-document-with-signature-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1,
      "pdf": "string",
      "name": "Ava Chen",
      "participants": {},
      "blocks": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | number | yes | The workspace where the new document will be created. |
| `pdf` | string | yes | The signed_id of the uploaded PDF blob. |
| `name` | string | yes | The name of the new document. |
| `participants` | object | yes | Participant attributes keyed by participant slot name. |
| `blocks` | object | yes | Signature block definitions keyed by block slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "id": 1,
      "name": "Ava Chen",
      "status": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `id` | number |  |
| `name` | string |  |
| `status` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Paperless API, this operation is `POST /documents` (base URL `https://app.paperless.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-document-with-signature-fields.md) for the provider-specific parameters and requirements.

