# Avalara AvaTax: Test Connection



```
POST https://connect.mindcloud.co/v2/universal/apps/avalara/actions/test-connection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avalara AvaTax `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avalara/actions/test-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avalara/actions/test-connection/run', {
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
      "authenticated": true,
      "authenticatedAccountId": 1,
      "authenticatedUserId": 1,
      "authenticatedUserName": "Ava Chen",
      "authenticationType": "string",
      "crmid": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticated` | boolean | Whether the request credentials were authenticated. |
| `authenticatedAccountId` | number | Authenticated AvaTax account ID. |
| `authenticatedUserId` | number | Authenticated AvaTax user ID. |
| `authenticatedUserName` | string | Authenticated AvaTax username. |
| `authenticationType` | string | Authentication mode used by AvaTax. |
| `crmid` | string | AvaTax CRM identifier. |
| `version` | string | AvaTax API version. |

## Native endpoint

Through the native Avalara AvaTax API, this operation is `GET utilities/ping` (base URL `{{credentials.environment}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-connection.md) for the provider-specific parameters and requirements.

