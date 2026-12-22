# OnePlan: Get Workplan User Levels

Retrieves workplan user levels from OnePlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/onePlan/actions/get-workplan-user-levels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnePlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onePlan/actions/get-workplan-user-levels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onePlan/actions/get-workplan-user-levels/run', {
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
      "0": "string",
      "1": "string",
      "2": "string",
      "3": "string",
      "4": "string",
      "99": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `0` | string |  |
| `1` | string |  |
| `2` | string |  |
| `3` | string |  |
| `4` | string |  |
| `99` | string |  |

## Native endpoint

Through the native OnePlan API, this operation is `GET /workplan/user/levels` (base URL `https://my.oneplan.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workplan-user-levels.md) for the provider-specific parameters and requirements.

