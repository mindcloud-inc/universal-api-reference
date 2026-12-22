# Dash.app: Search Assets

Finds assets in Dash.app by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/search-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dash.app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/search-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "criterion": "[object Object]",
    "from": "0",
    "pageSize": "100",
    "sorts[]": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/search-assets/run', {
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
      "sorts[]": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | string | no | Default: `SEARCH_FOR_VIEW`. Example: `SEARCH_FOR_VIEW`. |
| `criterion` | object | yes | Example: `[object Object]`. |
| `from` | number | yes | Default: `0`. |
| `pageSize` | number | yes | Default: `100`. |
| `sorts[]` | array<object> | yes | Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aggregations": {},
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
| `aggregations` | object |  |
| `results` | array<object> |  |
| `totalResults` | number |  |

## Native endpoint

Through the native Dash.app API, this operation is `POST /asset-searches` (base URL `https://api-v2.dash.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-assets.md) for the provider-specific parameters and requirements.

