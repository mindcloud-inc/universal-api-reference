# Helpjuice: List Activities

Retrieves activities from Helpjuice.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/list-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Helpjuice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/list-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/list-activities/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `actionType` | string | no | Filter activities by the action performed, such as create or update. |
| `chronologically` | boolean | no | Return activities ordered from oldest to newest. |
| `olderThan` | number | no | Filter activities that happened before the specified activity id. |
| `ownerId` | number | no | Filter activities by the user who performed them. |
| `reverseChronologically` | boolean | no | Return activities ordered from newest to oldest. |
| `trackableId` | number | no | Filter activities for a specific Helpjuice item id. |
| `trackableType` | string | no | Filter activities by Helpjuice trackable type such as Question or Category. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activities": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activities` | array<object> | The Helpjuice activities returned by the query. |
| `meta` | object | Pagination metadata for the activities collection. |

## Native endpoint

Through the native Helpjuice API, this operation is `GET /activities` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-activities.md) for the provider-specific parameters and requirements.

