# DatoCMS: List Model Fields

Retrieves fields for a model in DatoCMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/list-model-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DatoCMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/list-model-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelIdOrApiKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/list-model-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelIdOrApiKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelIdOrApiKey` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "apiKey": "string",
        "appearance": {
          "editor": "string",
          "parameters": {
            "toolbar": [
              "string"
            ]
          }
        },
        "deepFilteringEnabled": true,
        "defaultValue": "string",
        "fieldType": "string",
        "hint": "string",
        "label": "string",
        "localized": true,
        "position": 1
      },
      "id": "string",
      "relationships": {
        "fieldset": {
          "data": "string"
        },
        "itemType": {
          "data": {
            "id": "string",
            "type": "string"
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.apiKey` | string |  |
| `attributes.appearance.editor` | string |  |
| `attributes.appearance.parameters.toolbar` | array<string> |  |
| `attributes.deepFilteringEnabled` | boolean |  |
| `attributes.defaultValue` | string |  |
| `attributes.fieldType` | string |  |
| `attributes.hint` | string |  |
| `attributes.label` | string |  |
| `attributes.localized` | boolean |  |
| `attributes.position` | number |  |
| `id` | string |  |
| `relationships.fieldset.data` | string |  |
| `relationships.itemType.data.id` | string |  |
| `relationships.itemType.data.type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native DatoCMS API, this operation is `GET /item-types/:model_id_or_api_key/fields` (base URL `https://site-api.datocms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-model-fields.md) for the provider-specific parameters and requirements.

