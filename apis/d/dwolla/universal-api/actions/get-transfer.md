# Dwolla: Get Transfer

Retrieves details for a transfer from Dwolla.

```
POST https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/get-transfer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dwolla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/get-transfer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/get-transfer/run', {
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
| `id` | string | no | Dwolla transfer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {},
      "amount": {},
      "clearing": {},
      "created": "string",
      "id": "string",
      "individualAchId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links` | object | HAL links for related transfer resources. |
| `amount` | object | Transfer amount and currency. |
| `clearing` | object | Transfer clearing metadata. |
| `created` | string | Transfer creation timestamp. |
| `id` | string | Dwolla transfer identifier. |
| `individualAchId` | string | ACH identifier for the transfer when available. |
| `status` | string | Current Dwolla transfer status. |

## Native endpoint

Through the native Dwolla API, this operation is `GET /transfers/[:id]` (base URL `https://api-sandbox.dwolla.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transfer.md) for the provider-specific parameters and requirements.

