# Paradym: Retrieve Sd-Jwt Vc Credential Template

Retrieves an SD-JWT VC credential template from Paradym.

```
POST https://connect.mindcloud.co/v2/universal/apps/paradym/actions/retrieve-sd-jwt-vc-credential-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paradym `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paradym/actions/retrieve-sd-jwt-vc-credential-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "credentialTemplateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paradym/actions/retrieve-sd-jwt-vc-credential-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "credentialTemplateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `credentialTemplateId` | string | yes | The SD-JWT VC credential template ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Paradym API returns.

## Native endpoint

Through the native Paradym API, this operation is `GET /projects/:projectId/templates/credentials/sd-jwt-vc/:credentialTemplateId` (base URL `https://api.paradym.id/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-sd-jwt-vc-credential-template.md) for the provider-specific parameters and requirements.

