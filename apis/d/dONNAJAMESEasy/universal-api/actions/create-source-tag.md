# DONNAJAMES Easy: Create Source Tag

Creates a new source tag in DONNAJAMES Easy.

```
POST https://connect.mindcloud.co/v2/universal/apps/dONNAJAMESEasy/actions/create-source-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DONNAJAMES Easy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dONNAJAMESEasy/actions/create-source-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string",
    "name": "Ava Chen",
    "color": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dONNAJAMESEasy/actions/create-source-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string",
      "name": "Ava Chen",
      "color": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | Chatbot uuid |
| `name` | string | yes |  |
| `color` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "created_at": "string",
      "modified_at": "string",
      "name": "Ava Chen",
      "source_uuids": [
        "string"
      ],
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `created_at` | string |  |
| `modified_at` | string |  |
| `name` | string |  |
| `source_uuids` | array<string> |  |
| `uuid` | string |  |

## Native endpoint

Through the native DONNAJAMES Easy API, this operation is `POST chatbot/:uuid/source-tag/create` (base URL `https://app.gpt-trainer.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-source-tag.md) for the provider-specific parameters and requirements.

