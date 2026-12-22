# DNSFilter: Get Organization Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-organization-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DNSFilter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-organization-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-organization-settings/run', {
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
      "connection_method": "string",
      "diagnostics_level": "string",
      "fail_over_method": "string",
      "filtering_method": "string",
      "id": 1,
      "name": "Ava Chen",
      "privacy_mode": "string",
      "user_agents_auto_update": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connection_method` | string |  |
| `diagnostics_level` | string |  |
| `fail_over_method` | string |  |
| `filtering_method` | string |  |
| `id` | number |  |
| `name` | string |  |
| `privacy_mode` | string |  |
| `user_agents_auto_update` | boolean |  |

## Native endpoint

Through the native DNSFilter API, this operation is `GET /v1/organizations/settings` (base URL `https://api.dnsfilter.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-settings.md) for the provider-specific parameters and requirements.

