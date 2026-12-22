# Dash.app: Search Themes

Finds themes in Dash.app by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/search-themes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dash.app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/search-themes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "criterion": "[object Object]",
    "from": "0",
    "pageSize": "100",
    "sorts[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/search-themes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "criterion": "[object Object]",
      "from": "0",
      "pageSize": "100",
      "sorts[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `criterion` | string | yes | JSON string for the theme search criterion object. MindCloud currently serializes this Dash criterion correctly when provided as JSON text. Example: `[object Object]`. |
| `from` | number | yes | Zero-based result offset. Default: `0`. |
| `pageSize` | number | yes | Maximum number of results to return. Default: `100`. |
| `sorts[]` | array<object> | yes | Array of theme sort objects. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {}
      ],
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | array<object> |  |
| `totalResults` | number |  |

## Native endpoint

Through the native Dash.app API, this operation is `POST /theme-searches` (base URL `https://api-v2.dash.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-themes.md) for the provider-specific parameters and requirements.

