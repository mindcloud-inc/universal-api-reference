# Podio: Filter Items

Finds items in Podio using filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/podio/actions/filter-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podio/actions/filter-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podio/actions/filter-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "123456"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | number | yes | The app ID. Example: `123456`. |
| `filters` | object | no | The filters object to apply. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sortBy` | string | no | The sort order to use. |
| `sortDesc` | boolean | no | True to sort descending, false otherwise. |
| `limit` | number | no | The maximum number of items to return. Example: `30`. |
| `offset` | number | no | The offset into the returned items. Example: `0`. |
| `remember` | boolean | no | True if the view should be remembered, false otherwise. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filtered": 1,
      "items": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filtered` | number | Number of items matching the filter. |
| `items` | array<object> | Returned Podio items. |
| `total` | number | Total number of items in the app. |

## Native endpoint

Through the native Podio API, this operation is `POST /item/app/:app_id/filter/` (base URL `https://api.podio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/filter-items.md) for the provider-specific parameters and requirements.

