# QuickFile: List Bank Account Balances



```
POST https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/list-bank-account-balances/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/list-bank-account-balances/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nominalCodes": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/list-bank-account-balances/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nominalCodes": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nominalCodes` | number | yes | One or more QuickFile bank nominal codes to fetch balances for. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "nominalCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number | Current balance reported by QuickFile for the nominal code. |
| `nominalCode` | number | QuickFile bank nominal code. |

## Native endpoint

Through the native QuickFile API, this operation is `POST /bank/getaccountbalances` (base URL `https://api.quickfile.co.uk/1_2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bank-account-balances.md) for the provider-specific parameters and requirements.

