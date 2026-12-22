# Timeular: V2 List all Archived Activities

Retrieves archived activities from the Timeular v2 API.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v2-list-all-archived-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timeular `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v2-list-all-archived-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v2-list-all-archived-activities/run', {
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
      "archivedActivities": [
        {
          "color": "string",
          "id": "string",
          "integration": "string",
          "name": "Ava Chen"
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
| `archivedActivities[].color` | string |  |
| `archivedActivities[].id` | string |  |
| `archivedActivities[].integration` | string |  |
| `archivedActivities[].name` | string |  |

## Native endpoint

Through the native Timeular API, this operation is `GET /api/v2/archived-activities` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/v2-list-all-archived-activities.md) for the provider-specific parameters and requirements.

