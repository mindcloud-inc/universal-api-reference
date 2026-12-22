# SVAHNAR: Validate Agent Configuration

Validates an agent configuration in SVAHNAR.

```
POST https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/validate-agent-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SVAHNAR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/validate-agent-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "yamlString": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/validate-agent-configuration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "yamlString": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `yamlString` | string | yes | YAML string to validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "request_metadata": {},
      "status": "string",
      "suggestion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Detailed validation outcome message. |
| `request_metadata` | object | Response metadata including the request ID. |
| `status` | string | Validation result status. |
| `suggestion` | string | Optional suggestion when validation finds issues. |

## Native endpoint

Through the native SVAHNAR API, this operation is `POST /v1/agents/validate` (base URL `https://api.svahnar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-agent-configuration.md) for the provider-specific parameters and requirements.

