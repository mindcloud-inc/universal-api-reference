# ServiceTrade: Get OAuth2 Userinfo



```
POST https://connect.mindcloud.co/v2/universal/apps/serviceTrade/actions/get-oauth2-userinfo/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTrade `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceTrade/actions/get-oauth2-userinfo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceTrade/actions/get-oauth2-userinfo/run', {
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
      "account": {
        "id": 1,
        "name": "Ava Chen",
        "uri": "string"
      },
      "clientId": "string",
      "company": {
        "id": 1,
        "name": "Ava Chen",
        "status": "string",
        "uri": "string"
      },
      "environment": "string",
      "isDemo": true,
      "name": "Ava Chen",
      "status": "string",
      "timezone": "string",
      "type": "string",
      "uri": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account.id` | number |  |
| `account.name` | string |  |
| `account.uri` | string |  |
| `clientId` | string |  |
| `company.id` | number |  |
| `company.name` | string |  |
| `company.status` | string |  |
| `company.uri` | string |  |
| `environment` | string |  |
| `isDemo` | boolean |  |
| `name` | string |  |
| `status` | string |  |
| `timezone` | string |  |
| `type` | string |  |
| `uri` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native ServiceTrade API, this operation is `GET oauth2/userinfo` (base URL `https://api.servicetrade.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-oauth2-userinfo.md) for the provider-specific parameters and requirements.

