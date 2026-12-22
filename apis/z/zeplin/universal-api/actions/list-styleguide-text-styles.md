# Zeplin: List Styleguide Text Styles

Retrieves a list of styleguide text styles from Zeplin.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/list-styleguide-text-styles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zeplin `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/list-styleguide-text-styles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "styleguideId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/list-styleguide-text-styles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "styleguideId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `styleguideId` | string | yes | Styleguide id |
| `linkedProject` | string | no | Reference project id |
| `linkedStyleguide` | string | no | Reference styleguide id |
| `includeLinkedStyleguides` | boolean | no | Whether to include linked styleguides or not |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": {},
      "created": 1,
      "font_family": "string",
      "font_size": 1,
      "font_stretch": 1,
      "font_style": "string",
      "font_weight": 1,
      "id": "string",
      "line_height": 1,
      "name": "Ava Chen",
      "postscript_name": "Ava Chen",
      "source": {},
      "text_align": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | object |  |
| `created` | number |  |
| `font_family` | string |  |
| `font_size` | number |  |
| `font_stretch` | number |  |
| `font_style` | string |  |
| `font_weight` | number |  |
| `id` | string |  |
| `line_height` | number |  |
| `name` | string |  |
| `postscript_name` | string |  |
| `source` | object |  |
| `text_align` | string |  |

## Native endpoint

Through the native Zeplin API, this operation is `GET /styleguides/{styleguide_id}/text_styles` (base URL `https://api.zeplin.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-styleguide-text-styles.md) for the provider-specific parameters and requirements.

