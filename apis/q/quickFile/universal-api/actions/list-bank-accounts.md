# QuickFile: List Bank Accounts



```
POST https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/list-bank-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/list-bank-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/list-bank-accounts/run', {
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
      "bankId": 1,
      "bankType": "string",
      "isDefaultAccount": true,
      "isHidden": true,
      "logoPath": "string",
      "name": "Ava Chen",
      "nominalCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bankId` | number | QuickFile bank account identifier. |
| `bankType` | string | QuickFile bank account type. |
| `isDefaultAccount` | boolean | Whether this is the default bank account. |
| `isHidden` | boolean | Whether the bank account is hidden. |
| `logoPath` | string | Optional provider logo path. |
| `name` | string | Display name of the bank account. |
| `nominalCode` | number | Nominal ledger code for the bank account. |

## Native endpoint

Through the native QuickFile API, this operation is `POST /bank/getaccounts` (base URL `https://api.quickfile.co.uk/1_2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bank-accounts.md) for the provider-specific parameters and requirements.

