# SMSGlobal: List Shared Pools

Retrieves shared pools from the SMSGlobal account.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-shared-pools/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSGlobal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-shared-pools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-shared-pools/run', {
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
      "SharedPools": [
        {
          "id": 1,
          "name": "Ava Chen",
          "numbers": [
            {
              "msisdn": "string"
            }
          ],
          "size": 1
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
| `SharedPools[].id` | number | Shared pool identifier. |
| `SharedPools[].name` | string | Shared pool name. |
| `SharedPools[].numbers[].msisdn` | string | Mobile number in the shared pool. |
| `SharedPools[].size` | number | Number of numbers in the shared pool. |

## Native endpoint

Through the native SMSGlobal API, this operation is `GET /v2/sharedpool` (base URL `https://api.smsglobal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-shared-pools.md) for the provider-specific parameters and requirements.

