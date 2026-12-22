# Tako: Get Thin-Viz Default Schema

Retrieves a Thin-Viz default schema from Tako.

```
POST https://connect.mindcloud.co/v2/universal/apps/tako/actions/get-thin-viz-default-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tako `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tako/actions/get-thin-viz-default-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "schemaName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tako/actions/get-thin-viz-default-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "schemaName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `schemaName` | string | yes | Name of the default schema to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "component_templates": [
        {}
      ],
      "components": [
        "string"
      ],
      "description": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `component_templates` | array<object> | Template information for each component type |
| `components` | array<string> | List of component types |
| `description` | string | Schema description |
| `name` | string | Schema name (unique identifier) |

## Native endpoint

Through the native Tako API, this operation is `GET /v1/thin_viz/default_schema/{schema_name}/` (base URL `https://tako.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-thin-viz-default-schema.md) for the provider-specific parameters and requirements.

