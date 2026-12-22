# Dash.app: Get Grouped Preset Transformations

Retrieves grouped preset transformations from Dash.app.

```
POST https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/get-grouped-preset-transformations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dash.app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/get-grouped-preset-transformations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/get-grouped-preset-transformations/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "itemGroupTypes": [
        {}
      ],
      "ungroupedItems": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `itemGroupTypes` | array<object> |  |
| `ungroupedItems` | array<object> |  |

## Native endpoint

Through the native Dash.app API, this operation is `GET /grouped-preset-transformations` (base URL `https://api-v2.dash.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-grouped-preset-transformations.md) for the provider-specific parameters and requirements.

