# Seven: Format Number

Retrieves formatted phone number details from Seven.

```
POST https://connect.mindcloud.co/v2/universal/apps/seven/actions/format-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seven/actions/format-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "number": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seven/actions/format-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "number": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `number` | string | yes | The number to be queried. Multiple numbers must be separated by commas. You can enter almost any format; the API formats the number automatically. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier": "string",
      "country_code": "string",
      "country_iso": "string",
      "country_name": "Ava Chen",
      "international": "string",
      "international_formatted": "string",
      "national": "string",
      "network_type": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier` | string |  |
| `country_code` | string |  |
| `country_iso` | string |  |
| `country_name` | string |  |
| `international` | string |  |
| `international_formatted` | string |  |
| `national` | string |  |
| `network_type` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Seven API, this operation is `GET /lookup/format` (base URL `https://gateway.seven.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/format-number.md) for the provider-specific parameters and requirements.

