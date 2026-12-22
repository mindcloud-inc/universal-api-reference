# OnlineCheckWriter: List Wallets

Lists wallets available in the connected OnlineCheckWriter account.

```
POST https://connect.mindcloud.co/v2/universal/apps/onlineCheckWriter/actions/list-wallets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnlineCheckWriter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onlineCheckWriter/actions/list-wallets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onlineCheckWriter/actions/list-wallets/run', {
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
      "data": [
        {
          "availableBalance": "string",
          "bankAccountId": {},
          "bankAccountName": {},
          "bankAccountNatureType": {},
          "bankAccountNickName": {},
          "bankAccountNumber": "string",
          "currentBalance": "string",
          "id": "string",
          "walletName": "Ava Chen",
          "walletType": 1
        }
      ],
      "meta": {
        "currentPage": 1,
        "lastPage": 1,
        "perPage": 1,
        "total": 1
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].availableBalance` | string |  |
| `data[].bankAccountId` | object |  |
| `data[].bankAccountName` | object |  |
| `data[].bankAccountNatureType` | object |  |
| `data[].bankAccountNickName` | object |  |
| `data[].bankAccountNumber` | string |  |
| `data[].currentBalance` | string |  |
| `data[].id` | string |  |
| `data[].walletName` | string |  |
| `data[].walletType` | number |  |
| `meta.currentPage` | number |  |
| `meta.lastPage` | number |  |
| `meta.perPage` | number |  |
| `meta.total` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native OnlineCheckWriter API, this operation is `GET /wallet/` (base URL `https://test.onlinecheckwriter.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-wallets.md) for the provider-specific parameters and requirements.

