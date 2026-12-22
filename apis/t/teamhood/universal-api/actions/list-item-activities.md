# Teamhood: List Item Activities

Retrieves Teamhood item activities for a board and time range.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamhood/actions/list-item-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teamhood `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamhood/actions/list-item-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamhood/actions/list-item-activities/run', {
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
| `boardId` | string | no | The Teamhood board ID. |
| `endDate` | string | no | The inclusive activity window end in ISO 8601 format. |
| `startDate` | string | no | The inclusive activity window start in ISO 8601 format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entries": [
        {}
      ],
      "hasMore": true,
      "limit": 1,
      "offset": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entries` | array<object> | Board item activity entries for the requested time window. |
| `hasMore` | boolean | Whether more activity entries are available. |
| `limit` | number | The activity page size. |
| `offset` | number | The current activity result offset. |

## Native endpoint

Through the native Teamhood API, this operation is `POST /boards/:boardId/item-activities` (base URL `https://api-mindcloud1.teamhood.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-item-activities.md) for the provider-specific parameters and requirements.

