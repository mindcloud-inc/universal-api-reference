# Webflow: List Items

Retrieves staged collection items from Webflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/webflow/actions/list-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webflow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webflow/actions/list-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webflow/actions/list-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string"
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
| `collectionId` | string | yes | The unique identifier of the collection. |
| `name` | string | no | Optional name selector for returned items. |
| `slug` | string | no | Optional slug selector for returned items. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `offset` | number | no | Number of items to skip before returning results. |
| `limit` | number | no | Maximum number of items to return. |
| `sortBy` | string | no | Field used to sort returned items. |
| `sortOrder` | string | no | Sort direction for returned items. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | Collection items returned by the request. |
| `pagination` | object | Pagination metadata for the item list. |

## Native endpoint

Through the native Webflow API, this operation is `GET /collections/:collection_id/items` (base URL `https://api.webflow.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-items.md) for the provider-specific parameters and requirements.

