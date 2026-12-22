# Recombee: List Series Items

Retrieves items from a Recombee series.

```
POST https://connect.mindcloud.co/v2/universal/apps/recombee/actions/list-series-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recombee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recombee/actions/list-series-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "seriesId": "series-123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recombee/actions/list-series-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "seriesId": "series-123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `seriesId` | string | yes | Example: `series-123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "itemId": "string",
      "itemType": "string",
      "time": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `itemId` | string | Item ID contained in the series. |
| `itemType` | string | Type of series entry returned by Recombee. |
| `time` | number | Numeric ordering value stored for the series item. |

## Native endpoint

Through the native Recombee API, this operation is `GET /series/:seriesId/items/` (base URL `https://rapi.recombee.com/{{credentials.databaseId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-series-items.md) for the provider-specific parameters and requirements.

