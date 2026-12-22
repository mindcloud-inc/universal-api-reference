# Listclean: Get Verification Logs

Retrieves email verification logs from Listclean.

```
POST https://connect.mindcloud.co/v2/universal/apps/listclean/actions/get-verification-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Listclean `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/listclean/actions/get-verification-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/listclean/actions/get-verification-logs/run', {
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
      "credits_deducted": 1,
      "email": "ava@example.com",
      "entered": "string",
      "error_code": "string",
      "id": 1,
      "instance_name": "Ava Chen",
      "remarks": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits_deducted` | number | Credits deducted for the verification. |
| `email` | string | Verified email address. |
| `entered` | string | Log timestamp. |
| `error_code` | string | Provider error code. |
| `id` | number | Verification log ID. |
| `instance_name` | string | Listclean instance name. |
| `remarks` | string | Provider remarks. |
| `status` | string | Verification status. |

## Native endpoint

Through the native Listclean API, this operation is `GET /verify/email/logs` (base URL `https://api.listclean.xyz/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-verification-logs.md) for the provider-specific parameters and requirements.

