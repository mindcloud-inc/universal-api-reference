# Moskit: Search Deals

Finds deals in Moskit by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/moskit/actions/search-deals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moskit `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moskit/actions/search-deals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conditions[]": [
      {}
    ],
    "conditions[].expression": "like",
    "conditions[].field": "name"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moskit/actions/search-deals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conditions[]": [{}],
      "conditions[].expression": "like",
      "conditions[].field": "name"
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
| `conditions[]` | array<object> | yes | Array of search conditions. Each item needs a field, expression, and optional values array. |
| `conditions[].expression` | string | yes | Search expression such as like, one_of, null, or not_null. Example: `like`. |
| `conditions[].field` | string | yes | Search field key returned by GET /deals/search. Example: `name`. |
| `conditions[].values[]` | array<string> | no | Optional values array for the condition. Leave empty for null or not_null expressions. Example: `Negócio Casa X`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activities": [
        [
          {}
        ]
      ],
      "closeDate": "2026-05-07T12:00:00.000Z",
      "companies": [
        [
          {}
        ]
      ],
      "contacts": [
        [
          {}
        ]
      ],
      "createdBy": {
        "id": 1
      },
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "entityCustomFields": [
        [
          {}
        ]
      ],
      "id": 1,
      "lostReason": {
        "id": 1
      },
      "name": "Ava Chen",
      "origin": "string",
      "previsionCloseDate": "2026-05-07T12:00:00.000Z",
      "price": 1,
      "responsible": {
        "id": 1
      },
      "source": "string",
      "stage": {
        "id": 1
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activities[]` | array<object> |  |
| `activities[].id` | number |  |
| `closeDate` | date |  |
| `companies[]` | array<object> |  |
| `companies[].id` | number |  |
| `contacts[]` | array<object> |  |
| `contacts[].id` | number |  |
| `createdBy` | object |  |
| `createdBy.id` | number |  |
| `dateCreated` | date |  |
| `entityCustomFields[]` | array<object> |  |
| `id` | number |  |
| `lostReason` | object |  |
| `lostReason.id` | number |  |
| `name` | string |  |
| `origin` | string |  |
| `previsionCloseDate` | date |  |
| `price` | number |  |
| `responsible` | object |  |
| `responsible.id` | number |  |
| `source` | string |  |
| `stage` | object |  |
| `stage.id` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Moskit API, this operation is `POST deals/search` (base URL `https://api.ms.prod.moskit.services/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-deals.md) for the provider-specific parameters and requirements.

