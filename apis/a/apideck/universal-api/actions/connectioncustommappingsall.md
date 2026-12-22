# Apideck: List connection custom mappings

Retrieves connection custom mappings from Apideck Vault.

```
POST https://connect.mindcloud.co/v2/universal/apps/apideck/actions/connectioncustommappingsall/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apideck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apideck/actions/connectioncustommappingsall/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "unified_api": "string",
    "service_id": "string",
    "resource": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apideck/actions/connectioncustommappingsall/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "unified_api": "string",
      "service_id": "string",
      "resource": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `unified_api` | string | yes |  |
| `service_id` | string | yes |  |
| `resource` | string | yes |  |
| `resource_id` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "consumer_id": "string",
      "custom_field": true,
      "description": "string",
      "example": "string",
      "id": "string",
      "key": "string",
      "label": "string",
      "required": true,
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `consumer_id` | string |  |
| `custom_field` | boolean |  |
| `description` | string |  |
| `example` | string |  |
| `id` | string |  |
| `key` | string |  |
| `label` | string |  |
| `required` | boolean |  |
| `value` | string |  |

## Native endpoint

Through the native Apideck API, this operation is `GET /vault/connections/:unified_api/:service_id/:resource/custom-mappings` (base URL `https://unify.apideck.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/connectioncustommappingsall.md) for the provider-specific parameters and requirements.

