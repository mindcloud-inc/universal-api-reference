# Api2Convert: List Presets

Retrieves available conversion presets from Api2Convert.

```
POST https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/list-presets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Api2Convert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/list-presets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/list-presets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | string | no | Filter presets by category. |
| `target` | string | no | Filter presets by target format. |
| `filter` | string | no | Preset visibility filter supported by the Api2Convert API. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "id": "string",
      "name": "Ava Chen",
      "options": {},
      "scope": "string",
      "target": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Preset category. |
| `id` | string | Preset identifier. |
| `name` | string | Preset name. |
| `options` | object | Preset options. |
| `scope` | string | Preset scope. |
| `target` | string | Preset target format. |

## Native endpoint

Through the native Api2Convert API, this operation is `GET /presets` (base URL `https://api.api2convert.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-presets.md) for the provider-specific parameters and requirements.

