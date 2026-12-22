# MoySklad: Get counterparty report by ID

Retrieves the counterparty report from MoySklad by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-counterparty-report-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoySklad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-counterparty-report-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-counterparty-report-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | MoySklad counterparty ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": 1,
      "id": "string",
      "meta": {},
      "name": "Ava Chen",
      "profit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number |  |
| `id` | string |  |
| `meta` | object |  |
| `name` | string |  |
| `profit` | number |  |

## Native endpoint

Through the native MoySklad API, this operation is `GET report/counterparty/:id` (base URL `https://api.moysklad.ru/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-counterparty-report-by-id.md) for the provider-specific parameters and requirements.

