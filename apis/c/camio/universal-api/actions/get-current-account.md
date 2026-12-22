# Camio: Get Current Account

Retrieves the current account from Camio.

```
POST https://connect.mindcloud.co/v2/universal/apps/camio/actions/get-current-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Camio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/camio/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/camio/actions/get-current-account/run', {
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
      "billing": {},
      "plans": [
        {}
      ],
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billing` | object | Billing metadata returned by Camio. |
| `plans` | array<object> | Plans attached to the account. |
| `userId` | string | The Camio account owner user id. |

## Native endpoint

Through the native Camio API, this operation is `GET /accounts` (base URL `https://camio.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-account.md) for the provider-specific parameters and requirements.

