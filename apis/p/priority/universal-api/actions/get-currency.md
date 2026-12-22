# Priority: Get Currency

Retrieves a currency from Priority.

```
POST https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-currency/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Priority `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-currency/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "code": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-currency/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "code": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | yes | Priority currency code key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CODE": "string",
      "CODEISO": "string",
      "EXCH": 1,
      "EXCHDATE": "2026-05-07T12:00:00.000Z",
      "NAME": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CODE` | string |  |
| `CODEISO` | string |  |
| `EXCH` | number |  |
| `EXCHDATE` | date |  |
| `NAME` | string |  |

## Native endpoint

Through the native Priority API, this operation is `GET /CURRENCIES(CODE=':code')` (base URL `https://t.eu.priority-connect.online/odata/Priority/tabbtd38.ini/usdemo`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-currency.md) for the provider-specific parameters and requirements.

