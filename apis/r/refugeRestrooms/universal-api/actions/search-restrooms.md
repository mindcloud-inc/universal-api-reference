# Refuge Restrooms: Search Restrooms



```
POST https://connect.mindcloud.co/v2/universal/apps/refugeRestrooms/actions/search-restrooms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Refuge Restrooms `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/refugeRestrooms/actions/search-restrooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/refugeRestrooms/actions/search-restrooms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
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
| `query` | string | yes | Full-text search query for restroom records. |
| `ada` | boolean | no | Only return restrooms that are ADA accessible. |
| `unisex` | boolean | no | Only return restrooms that are unisex. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resultOffset` | number | no | Pad a number of results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessible": true,
      "approved": true,
      "changing_table": true,
      "city": "string",
      "comment": "string",
      "country": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "directions": "string",
      "downvote": 1,
      "edit_id": 1,
      "id": 1,
      "latitude": 1,
      "longitude": 1,
      "name": "Ava Chen",
      "state": "string",
      "street": "string",
      "unisex": true,
      "updated_at": "2026-05-07T12:00:00.000Z",
      "upvote": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessible` | boolean |  |
| `approved` | boolean |  |
| `changing_table` | boolean |  |
| `city` | string |  |
| `comment` | string |  |
| `country` | string |  |
| `created_at` | date |  |
| `directions` | string |  |
| `downvote` | number |  |
| `edit_id` | number |  |
| `id` | number |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `name` | string |  |
| `state` | string |  |
| `street` | string |  |
| `unisex` | boolean |  |
| `updated_at` | date |  |
| `upvote` | number |  |

## Native endpoint

Through the native Refuge Restrooms API, this operation is `GET /v1/restrooms/search` (base URL `https://www.refugerestrooms.org/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-restrooms.md) for the provider-specific parameters and requirements.

