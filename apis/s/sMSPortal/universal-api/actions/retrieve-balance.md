# SMSPortal: Retrieve Balance



```
POST https://connect.mindcloud.co/v2/universal/apps/sMSPortal/actions/retrieve-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSPortal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSPortal/actions/retrieve-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSPortal/actions/retrieve-balance/run', {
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
      "balance": 1,
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number | Current available SMS credit balance for the authenticated account. |
| `statusCode` | number | HTTP status code returned by the SMSPortal balance endpoint. |

## Native endpoint

Through the native SMSPortal API, this operation is `GET /Balance` (base URL `https://rest.smsportal.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-balance.md) for the provider-specific parameters and requirements.

