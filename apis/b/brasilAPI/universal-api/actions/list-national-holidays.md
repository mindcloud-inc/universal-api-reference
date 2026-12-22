# Brasil API: List National Holidays

Retrieves Brazilian national holidays from Brasil API by year.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-national-holidays/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-national-holidays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ano": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-national-holidays/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ano": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ano` | string | yes | The year to list national holidays for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "fullName": "Ava Chen",
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `fullName` | string |  |
| `name` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /feriados/v1/{ano}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-national-holidays.md) for the provider-specific parameters and requirements.

