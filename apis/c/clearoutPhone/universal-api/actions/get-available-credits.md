# ClearoutPhone: Get Available Credits

Retrieves the available credits from ClearoutPhone.

```
POST https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/get-available-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClearoutPhone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/get-available-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/get-available-credits/run', {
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
      "availableCredits": 1,
      "credits": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableCredits` | number | Number of ClearoutPhone credits currently available. |
| `credits` | object | Detailed ClearoutPhone credit breakdown. |

## Native endpoint

Through the native ClearoutPhone API, this operation is `GET /phonenumber/getcredits` (base URL `https://api.clearoutphone.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-available-credits.md) for the provider-specific parameters and requirements.

