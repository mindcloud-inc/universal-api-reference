# Transifex: List Project Languages



```
POST https://connect.mindcloud.co/v2/universal/apps/transifex/actions/list-project-languages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transifex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transifex/actions/list-project-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transifex/actions/list-project-languages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The Transifex project identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "code": "string",
        "name": "Ava Chen",
        "plural_equation": "string",
        "plural_rules": {
          "one": "string",
          "other": "string"
        },
        "rtl": true
      },
      "id": "string",
      "links": {
        "self": "https://example.com"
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
| `attributes.code` | string |  |
| `attributes.name` | string |  |
| `attributes.plural_equation` | string |  |
| `attributes.plural_rules.one` | string |  |
| `attributes.plural_rules.other` | string |  |
| `attributes.rtl` | boolean |  |
| `id` | string |  |
| `links.self` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Transifex API, this operation is `GET /projects/:project_id/languages` (base URL `https://rest.api.transifex.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-languages.md) for the provider-specific parameters and requirements.

