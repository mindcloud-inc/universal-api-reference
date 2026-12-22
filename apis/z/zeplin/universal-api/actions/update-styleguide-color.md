# Zeplin: Update Styleguide Color

Updates an existing styleguide color in Zeplin.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/update-styleguide-color/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zeplin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/update-styleguide-color/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "styleguideId": "string",
    "colorId": "string",
    "name": "Ava Chen",
    "r": 1,
    "g": 1,
    "b": 1,
    "a": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/update-styleguide-color/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "styleguideId": "string",
      "colorId": "string",
      "name": "Ava Chen",
      "r": 1,
      "g": 1,
      "b": 1,
      "a": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `styleguideId` | string | yes | Styleguide id |
| `colorId` | string | yes | Color id |
| `name` | string | yes | Name of the color |
| `r` | number | yes | Red component of the color |
| `g` | number | yes | Green component of the color |
| `b` | number | yes | Blue component of the color |
| `a` | number | yes | Alpha component of the color |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Zeplin API returns.

## Native endpoint

Through the native Zeplin API, this operation is `PATCH /styleguides/{styleguide_id}/colors/{color_id}` (base URL `https://api.zeplin.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-styleguide-color.md) for the provider-specific parameters and requirements.

