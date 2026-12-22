# Paradym: Update Presentation Template

Updates a presentation template in Paradym.

```
POST https://connect.mindcloud.co/v2/universal/apps/paradym/actions/update-presentation-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paradym `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paradym/actions/update-presentation-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "presentationTemplateId": "string",
    "name": "Ava Chen",
    "description": "string",
    "credentials[0].type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paradym/actions/update-presentation-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "presentationTemplateId": "string",
      "name": "Ava Chen",
      "description": "string",
      "credentials[0].type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `presentationTemplateId` | string | yes | The presentation template ID. |
| `name` | string | yes |  |
| `description` | string | yes |  |
| `credentials[0].type` | string | yes | The SD-JWT VC type to request in the presentation template. |
| `credentials[0].name` | string | no | Label for the requested credential in the template. Default: `MindCloud Test Credential Request`. |
| `credentials[0].description` | string | no | Description for the requested credential in the template. Default: `Request the test subject full name`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Paradym API returns.

## Native endpoint

Through the native Paradym API, this operation is `PUT /projects/:projectId/templates/presentations/:presentationTemplateId` (base URL `https://api.paradym.id/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-presentation-template.md) for the provider-specific parameters and requirements.

