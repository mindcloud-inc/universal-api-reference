# AdvantShop: Get Bonus Card Settings

Retrieves bonus card settings from AdvantShop.

```
POST https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/get-bonus-card-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AdvantShop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/get-bonus-card-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/get-bonus-card-settings/run', {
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
      "bonusFirstPercent": 1,
      "bonusPercent": 1,
      "isEnabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bonusFirstPercent` | number |  |
| `bonusPercent` | number |  |
| `isEnabled` | boolean |  |

## Native endpoint

Through the native AdvantShop API, this operation is `GET /bonus-cards/settings` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bonus-card-settings.md) for the provider-specific parameters and requirements.

