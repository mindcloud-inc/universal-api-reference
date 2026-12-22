# Reward Sciences: Track Activity



```
POST https://connect.mindcloud.co/v2/universal/apps/rewardSciences/actions/track-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reward Sciences `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rewardSciences/actions/track-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idp": "string",
    "identity": "string",
    "activityType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rewardSciences/actions/track-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idp": "string",
      "identity": "string",
      "activityType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idp` | string | yes | Identity provider name. |
| `identity` | string | yes | Identity value within the provider. |
| `activityType` | string | yes | Case-insensitive activity identifier. |
| `fields` | object | no | Optional custom metadata object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "user_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Tracked activity ID. |
| `user_id` | number | User ID associated with the tracked activity. |

## Native endpoint

Through the native Reward Sciences API, this operation is `POST /activities` (base URL `https://api.rewardsciences.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-activity.md) for the provider-specific parameters and requirements.

