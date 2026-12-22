# Transloadit: Delete Template

Deletes an existing template from Transloadit.

```
POST https://connect.mindcloud.co/v2/universal/apps/transloadit/actions/delete-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transloadit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transloadit/actions/delete-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string",
    "params": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transloadit/actions/delete-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string",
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
| `templateId` | string | yes | The ID of the template to delete. |
| `params` | string | yes | JSON string required by Transloadit for template deletion requests. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "ok": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Human-readable result message. |
| `ok` | string | Status code returned by Transloadit for template deletion. |

## Native endpoint

Through the native Transloadit API, this operation is `DELETE /templates/:templateId` (base URL `https://api2.transloadit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-template.md) for the provider-specific parameters and requirements.

