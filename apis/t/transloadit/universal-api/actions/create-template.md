# Transloadit: Create Template

Creates a new template in Transloadit.

```
POST https://connect.mindcloud.co/v2/universal/apps/transloadit/actions/create-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transloadit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transloadit/actions/create-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transloadit/actions/create-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params` | string | yes | JSON string containing the Transloadit template definition and metadata. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": {},
      "id": "string",
      "message": "string",
      "name": "Ava Chen",
      "ok": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | object | Stored template content definition. |
| `id` | string | Created template ID. |
| `message` | string | Human-readable result message. |
| `name` | string | Created template name. |
| `ok` | string | Status code returned by Transloadit for template creation. |

## Native endpoint

Through the native Transloadit API, this operation is `POST /templates` (base URL `https://api2.transloadit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-template.md) for the provider-specific parameters and requirements.

