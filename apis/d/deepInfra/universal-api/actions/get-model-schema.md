# Deep Infra: Get Model Schema



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-model-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-model-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelName": "Ava Chen",
    "variantKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-model-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelName": "Ava Chen",
      "variantKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelName` | string | yes | DeepInfra model identifier from the model URL path. |
| `variantKey` | string | yes | Schema variant key from the model schema URL path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fields_in": {
        "description": "string",
        "ftype": "string",
        "name": "Ava Chen"
      },
      "schema_in": {},
      "schema_out": {},
      "schema_stream": {},
      "variant": {
        "key": "string",
        "url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fields_in` | array<object> | Input field definitions. |
| `fields_in.description` | string | Input field description. |
| `fields_in.ftype` | string | Input field type. |
| `fields_in.name` | string | Input field name. |
| `schema_in` | object | Input JSON schema. |
| `schema_out` | object | Output JSON schema. |
| `schema_stream` | object | Streaming output JSON schema. |
| `variant` | object | Schema variant metadata. |
| `variant.key` | string | Schema variant key. |
| `variant.url` | string | Variant documentation or resource URL. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /models/:model_name/schema/:variantKey` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-model-schema.md) for the provider-specific parameters and requirements.

