# openpm: Get Package AI Plugin Manifest



```
POST https://connect.mindcloud.co/v2/universal/apps/openpm/actions/get-package-ai-plugin-manifest/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a openpm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openpm/actions/get-package-ai-plugin-manifest/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "packageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openpm/actions/get-package-ai-plugin-manifest/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "packageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `packageId` | string | yes | Package ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "api": {},
      "auth": {},
      "contact_email": "ava@example.com",
      "description_for_human": "string",
      "description_for_model": "string",
      "legal_info_url": "https://example.com",
      "logo_url": "https://example.com",
      "name_for_human": "Ava Chen",
      "name_for_model": "Ava Chen",
      "schema_version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api` | object | Plugin API configuration. |
| `auth` | object | Plugin authentication configuration. |
| `contact_email` | string | Plugin contact email. |
| `description_for_human` | string | Human-readable plugin description. |
| `description_for_model` | string | Model-facing plugin description. |
| `legal_info_url` | string | Plugin legal information URL. |
| `logo_url` | string | Plugin logo URL. |
| `name_for_human` | string | Human-readable plugin name. |
| `name_for_model` | string | Model-facing plugin name. |
| `schema_version` | string | AI plugin manifest schema version. |

## Native endpoint

Through the native openpm API, this operation is `GET /packages/:packageId/ai-plugin` (base URL `https://openpm.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-package-ai-plugin-manifest.md) for the provider-specific parameters and requirements.

