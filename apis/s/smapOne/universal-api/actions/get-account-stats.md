# smapOne: Get account stats

Retrieves account statistics from smapOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-account-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smapOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-account-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-account-stats/run', {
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
      "categoryCount": 1,
      "dataCount": 1,
      "smapCount": 1,
      "subscriptionType": "string",
      "systemVersion": "string",
      "userCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryCount` | number |  |
| `dataCount` | number |  |
| `smapCount` | number |  |
| `subscriptionType` | string |  |
| `systemVersion` | string |  |
| `userCount` | number |  |

## Native endpoint

Through the native smapOne API, this operation is `GET /intern/Account/Stats` (base URL `https://platform.smapone.com/Backend`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-stats.md) for the provider-specific parameters and requirements.

