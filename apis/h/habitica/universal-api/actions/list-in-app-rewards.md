# Habitica: List In-App Rewards

Retrieves in-app rewards from Habitica.

```
POST https://connect.mindcloud.co/v2/universal/apps/habitica/actions/list-in-app-rewards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Habitica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/habitica/actions/list-in-app-rewards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/habitica/actions/list-in-app-rewards/run', {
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
      "currency": "string",
      "isSuggested": true,
      "key": "string",
      "klass": "string",
      "notes": "string",
      "pinType": "string",
      "set": "string",
      "text": "string",
      "type": "string",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `isSuggested` | boolean |  |
| `key` | string |  |
| `klass` | string |  |
| `notes` | string |  |
| `pinType` | string |  |
| `set` | string |  |
| `text` | string |  |
| `type` | string |  |
| `value` | number |  |

## Native endpoint

Through the native Habitica API, this operation is `GET /user/in-app-rewards` (base URL `https://habitica.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-in-app-rewards.md) for the provider-specific parameters and requirements.

