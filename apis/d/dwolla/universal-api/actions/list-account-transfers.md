# Dwolla: List Account Transfers

Finds transfers for a Dwolla account by filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/list-account-transfers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dwolla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/list-account-transfers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/list-account-transfers/run', {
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
| `id` | string | no | Dwolla account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_embedded": {},
      "_links": {},
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_embedded` | object | Embedded transfer rows returned by Dwolla. |
| `_links` | object | HAL pagination and navigation links for the account transfer collection. |
| `total` | number | Total number of matching transfers. |

## Native endpoint

Through the native Dwolla API, this operation is `GET /accounts/[:id]/transfers` (base URL `https://api-sandbox.dwolla.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-account-transfers.md) for the provider-specific parameters and requirements.

