# Fivetran: Get Account Info

Retrieves account details for your Fivetran account.

```
POST https://connect.mindcloud.co/v2/universal/apps/fivetran/actions/get-account-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fivetran `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fivetran/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fivetran/actions/get-account-info/run', {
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
      "accountId": "string",
      "accountName": "Ava Chen",
      "systemKeyId": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | Fivetran account identifier. |
| `accountName` | string | Fivetran account name. |
| `systemKeyId` | string | System API key identifier when a system key authenticates the request. |
| `userId` | string | User API key identifier when a user key authenticates the request. |

## Native endpoint

Through the native Fivetran API, this operation is `GET /account/info` (base URL `https://api.fivetran.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-info.md) for the provider-specific parameters and requirements.

