# Refuge Restrooms: Search Restrooms by Date



```
POST https://connect.mindcloud.co/v2/universal/apps/refugeRestrooms/actions/search-restrooms-by-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Refuge Restrooms `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/refugeRestrooms/actions/search-restrooms-by-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "day": 1,
    "month": 1,
    "year": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/refugeRestrooms/actions/search-restrooms-by-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "day": 1,
      "month": 1,
      "year": 1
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
| `day` | number | yes | Day of the date filter. |
| `month` | number | yes | Month of the date filter. |
| `year` | number | yes | Year of the date filter. |
| `updated` | boolean | no | Return records updated, rather than created, since the given date. |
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

Through the native Refuge Restrooms API, this operation is `GET /v1/restrooms/by_date` (base URL `https://www.refugerestrooms.org/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-restrooms-by-date.md) for the provider-specific parameters and requirements.

