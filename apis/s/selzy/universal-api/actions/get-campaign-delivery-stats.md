# Selzy: Get Campaign Delivery Stats

Retrieves campaign delivery stats from Selzy.

```
POST https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-campaign-delivery-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Selzy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-campaign-delivery-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-campaign-delivery-stats/run', {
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
      "result": {
        "file_to_download": "string",
        "status": "string",
        "task_type": "string",
        "task_uuid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result.file_to_download` | string |  |
| `result.status` | string |  |
| `result.task_type` | string |  |
| `result.task_uuid` | string |  |

## Native endpoint

Through the native Selzy API, this operation is `POST getCampaignDeliveryStats` (base URL `https://api.selzy.com/en/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-delivery-stats.md) for the provider-specific parameters and requirements.

