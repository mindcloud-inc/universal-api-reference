# SMSGlobal: List Opt-Outs

Retrieves opted-out numbers from the SMSGlobal account.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-opt-outs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSGlobal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-opt-outs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-opt-outs/run', {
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
      "limit": 1,
      "offset": 1,
      "optouts": [
        {
          "number": "string",
          "status": "string"
        }
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `limit` | number | Number of opt-out rows returned. |
| `offset` | number | Pagination offset. |
| `optouts[].number` | string | Opted-out mobile number. |
| `optouts[].status` | string | Opt-out validation status. |
| `total` | number | Total number of opt-out rows. |

## Native endpoint

Through the native SMSGlobal API, this operation is `GET /v2/opt-outs` (base URL `https://api.smsglobal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-opt-outs.md) for the provider-specific parameters and requirements.

