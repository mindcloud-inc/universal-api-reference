# DataForB2B: Delete Webhook Subscription

Deletes a webhook subscription from DataForB2B.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/delete-webhook-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForB2B `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/delete-webhook-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/delete-webhook-subscription/run', {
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
      "deleted": true,
      "orphaned_profiles_cleaned": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean |  |
| `orphaned_profiles_cleaned` | number |  |

## Native endpoint

Through the native DataForB2B API, this operation is `DELETE /webhooks` (base URL `https://api.dataforb2b.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-webhook-subscription.md) for the provider-specific parameters and requirements.

