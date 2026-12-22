# Elastic Cloud: Get Extension

Retrieves an extension from Elastic Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/get-extension/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Elastic Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/get-extension/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "extensionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/get-extension/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "extensionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `extensionId` | string | yes | Identifier for the extension. |
| `includeDeployments` | boolean | no | Include deployments that reference this extension. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "extensionType": "string",
      "fileMetadata": {
        "url": "https://example.com"
      },
      "id": "string",
      "name": "Ava Chen",
      "organizationId": "string",
      "url": "https://example.com",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `extensionType` | string |  |
| `fileMetadata.url` | string |  |
| `id` | string |  |
| `name` | string |  |
| `organizationId` | string |  |
| `url` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Elastic Cloud API, this operation is `GET /deployments/extensions/:extension_id` (base URL `https://api.elastic-cloud.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-extension.md) for the provider-specific parameters and requirements.

