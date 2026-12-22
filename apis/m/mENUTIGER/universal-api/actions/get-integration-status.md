# MENU TIGER: Get Integration Status



```
POST https://connect.mindcloud.co/v2/universal/apps/mENUTIGER/actions/get-integration-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MENU TIGER `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mENUTIGER/actions/get-integration-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mENUTIGER/actions/get-integration-status/run', {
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
      "data": {
        "name": "Ava Chen",
        "restaurantUrl": "https://example.com"
      },
      "msg": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Integration status payload. |
| `data.name` | string | Restaurant name returned by MENU TIGER. |
| `data.restaurantUrl` | string | Restaurant URL slug returned by MENU TIGER. |
| `msg` | string | Provider status message. |
| `success` | boolean | Whether the MENU TIGER integration status call succeeded. |

## Native endpoint

Through the native MENU TIGER API, this operation is `GET /zapier/status` (base URL `https://alb.menutigr.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-integration-status.md) for the provider-specific parameters and requirements.

