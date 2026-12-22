# Federal Reserve Economic Data: List Series Categories

Retrieves categories for a series from Federal Reserve Economic Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/federalReserveEconomicData/actions/list-series-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Federal Reserve Economic Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/federalReserveEconomicData/actions/list-series-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "series_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/federalReserveEconomicData/actions/list-series-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "series_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `series_id` | string | yes | The id for a series. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categories": [
        {
          "id": 1,
          "name": "Ava Chen",
          "parent_id": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories[].id` | number |  |
| `categories[].name` | string |  |
| `categories[].parent_id` | number |  |

## Native endpoint

Through the native Federal Reserve Economic Data API, this operation is `GET /fred/series/categories` (base URL `https://api.stlouisfed.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-series-categories.md) for the provider-specific parameters and requirements.

