# Formatting: Format Currency

Formats currency in the Formatting app.

```
POST https://connect.mindcloud.co/v2/universal/apps/formatting/actions/format-currency/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formatting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formatting/actions/format-currency/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": 1,
    "currency": "USD"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formatting/actions/format-currency/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": 1,
      "currency": "USD"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | number | yes | The number to format as currency. |
| `currency` | string | yes | The ISO currency code. Default: `USD`. |
| `locale` | string | no | The locale to use for formatting. Default: `en-US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "formattedCurrency": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formattedCurrency` | string |  |

## Native endpoint

Through the native Formatting API, this operation is `POST /post` (base URL `https://postman-echo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/format-currency.md) for the provider-specific parameters and requirements.

