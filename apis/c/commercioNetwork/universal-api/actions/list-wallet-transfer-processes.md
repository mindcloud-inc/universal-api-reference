# CommercioNetwork: List Wallet Transfer Processes

Retrieves wallet transfer processes from CommercioNetwork.

```
POST https://connect.mindcloud.co/v2/universal/apps/commercioNetwork/actions/list-wallet-transfer-processes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CommercioNetwork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commercioNetwork/actions/list-wallet-transfer-processes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/commercioNetwork/actions/list-wallet-transfer-processes/run', {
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
      "paging": {},
      "processes": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `paging` | object | Cursor pagination metadata from the provider. |
| `processes` | array<object> | The wallet transfer processes visible to the account. |

## Native endpoint

Through the native CommercioNetwork API, this operation is `GET /wallet/transfers/process` (base URL `https://dev-api.commercio.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-wallet-transfer-processes.md) for the provider-specific parameters and requirements.

