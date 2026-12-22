# Selzy: List Campaigns

Retrieves campaigns from Selzy.

```
POST https://connect.mindcloud.co/v2/universal/apps/selzy/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Selzy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selzy/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/selzy/actions/list-campaigns/run', {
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
      "result": [
        {
          "id": 1,
          "list_id": 1,
          "message_id": 1,
          "sender_email": "ava@example.com",
          "sender_name": "Ava Chen",
          "start_time": "string",
          "stats_url": "https://example.com",
          "status": "string",
          "subject": "string"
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
| `result[].id` | number |  |
| `result[].list_id` | number |  |
| `result[].message_id` | number |  |
| `result[].sender_email` | string |  |
| `result[].sender_name` | string |  |
| `result[].start_time` | string |  |
| `result[].stats_url` | string |  |
| `result[].status` | string |  |
| `result[].subject` | string |  |

## Native endpoint

Through the native Selzy API, this operation is `POST getCampaigns` (base URL `https://api.selzy.com/en/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

