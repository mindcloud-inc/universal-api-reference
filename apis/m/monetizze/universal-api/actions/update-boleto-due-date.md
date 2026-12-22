# Monetizze: Update Boleto Due Date

Updates a boleto due date in Monetizze.

```
POST https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/update-boleto-due-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Monetizze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/update-boleto-due-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transaction": 1,
    "dueDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/update-boleto-due-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transaction": 1,
      "dueDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transaction` | number | yes | Sale code whose boleto due date should be updated. |
| `dueDate` | string | yes | New boleto due date in yyyy-mm-dd format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "status": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string | Provider error message when the boleto update fails. |
| `status` | number | HTTP-style status returned by Monetizze for the boleto update. |
| `url` | string | Boleto URL returned by Monetizze when applicable. |

## Native endpoint

Through the native Monetizze API, this operation is `POST /boleto` (base URL `https://api.monetizze.com.br/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-boleto-due-date.md) for the provider-specific parameters and requirements.

