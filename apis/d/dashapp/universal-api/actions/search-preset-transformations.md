# Dash.app: Search Preset Transformations

Finds preset transformations in Dash.app by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/search-preset-transformations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dash.app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/search-preset-transformations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "criterion": "[object Object]",
    "from": "0",
    "pageSize": "100"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/search-preset-transformations/run', {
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
      "pageSize": "100"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `criterion` | object | yes | Preset transformation search criterion object. Example: `[object Object]`. |
| `from` | number | yes | Zero-based result offset. Default: `0`. |
| `pageSize` | number | yes | Maximum number of results to return. Default: `100`. |
| `sorts[]` | array<object> | no | Array of preset transformation sort objects. Example: `[object Object]`. |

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

Through the native Dash.app API, this operation is `POST /preset-transformation-searches` (base URL `https://api-v2.dash.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-preset-transformations.md) for the provider-specific parameters and requirements.

