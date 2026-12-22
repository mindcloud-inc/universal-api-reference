# smapOne: Get account

Retrieves the current account from smapOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smapOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-account/run', {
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
      "availableFeatures": [
        "string"
      ],
      "companyName": "Ava Chen",
      "email": "ava@example.com",
      "roles": [
        "string"
      ],
      "subscriptionId": "string",
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableFeatures` | array<string> |  |
| `companyName` | string |  |
| `email` | string |  |
| `roles` | array<string> |  |
| `subscriptionId` | string |  |
| `userName` | string |  |

## Native endpoint

Through the native smapOne API, this operation is `GET /intern/Account` (base URL `https://platform.smapone.com/Backend`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

