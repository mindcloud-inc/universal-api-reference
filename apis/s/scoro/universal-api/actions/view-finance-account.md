# Scoro: View Finance Account

Retrieves finance account details from Scoro.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-finance-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-finance-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-finance-account/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | Scoro finance account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account_id": 1,
      "account_symbol": "string",
      "is_active": 1,
      "name": "Ava Chen",
      "parent_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_id` | number |  |
| `account_symbol` | string |  |
| `is_active` | number |  |
| `name` | string |  |
| `parent_id` | number |  |

## Native endpoint

Through the native Scoro API, this operation is `POST financeAccounts/view/:id` (base URL `{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-finance-account.md) for the provider-specific parameters and requirements.

