# Common Ninja: Get Widget Type Schema

Retrieves a widget type schema from Common Ninja.

```
POST https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-widget-type-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Common Ninja `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-widget-type-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-widget-type-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The widget type ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$id": "string",
      "$schema": "string",
      "allOf": [
        {}
      ],
      "definitions": {},
      "properties": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$id` | string |  |
| `$schema` | string |  |
| `allOf` | array<object> |  |
| `definitions` | object |  |
| `properties` | object |  |

## Native endpoint

Through the native Common Ninja API, this operation is `GET /widget-types/:id/schema` (base URL `https://api.commoninja.com/platform/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-widget-type-schema.md) for the provider-specific parameters and requirements.

