# Transifex: List Resource Translations



```
POST https://connect.mindcloud.co/v2/universal/apps/transifex/actions/list-resource-translations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transifex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transifex/actions/list-resource-translations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filterLanguage": "string",
    "filterResource": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transifex/actions/list-resource-translations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filterLanguage": "string",
      "filterResource": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterLanguage` | string | yes | Return translations for this language id. |
| `filterResource` | string | yes | Return translations for this resource id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "datetime_created": "2026-05-07T12:00:00.000Z",
        "datetime_translated": "2026-05-07T12:00:00.000Z",
        "finalized": true,
        "origin": "string",
        "proofread": true,
        "reviewed": true,
        "strings": {
          "other": "string"
        }
      },
      "id": "string",
      "links": {
        "self": "https://example.com"
      },
      "relationships": {
        "language": {
          "data": {
            "id": "string",
            "type": "string"
          },
          "links": {
            "related": "https://example.com"
          }
        },
        "resource_string": {
          "data": {
            "id": "string",
            "type": "string"
          },
          "links": {
            "related": "https://example.com"
          }
        },
        "resource": {
          "data": {
            "id": "string",
            "type": "string"
          },
          "links": {
            "related": "https://example.com"
          }
        },
        "translator": {
          "data": {
            "id": "string",
            "type": "string"
          },
          "links": {
            "related": "https://example.com"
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
| `attributes.datetime_created` | date |  |
| `attributes.datetime_translated` | date |  |
| `attributes.finalized` | boolean |  |
| `attributes.origin` | string |  |
| `attributes.proofread` | boolean |  |
| `attributes.reviewed` | boolean |  |
| `attributes.strings.other` | string |  |
| `id` | string |  |
| `links.self` | string |  |
| `relationships.language.data.id` | string |  |
| `relationships.language.data.type` | string |  |
| `relationships.language.links.related` | string |  |
| `relationships.resource_string.data.id` | string |  |
| `relationships.resource_string.data.type` | string |  |
| `relationships.resource_string.links.related` | string |  |
| `relationships.resource.data.id` | string |  |
| `relationships.resource.data.type` | string |  |
| `relationships.resource.links.related` | string |  |
| `relationships.translator.data.id` | string |  |
| `relationships.translator.data.type` | string |  |
| `relationships.translator.links.related` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Transifex API, this operation is `GET /resource_translations` (base URL `https://rest.api.transifex.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-resource-translations.md) for the provider-specific parameters and requirements.

