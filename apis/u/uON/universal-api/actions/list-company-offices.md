# U-ON: List Company Offices

Retrieves company office records stored in U-ON.

```
POST https://connect.mindcloud.co/v2/universal/apps/uON/actions/list-company-offices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a U-ON `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uON/actions/list-company-offices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uON/actions/list-company-offices/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "city": "string",
      "id": 1,
      "name": "Ava Chen",
      "phones": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Адрес / Address |
| `city` | string | Город / City |
| `id` | number | ID / ID |
| `name` | string | Название / Name |
| `phones` | string | Телефоны / Phones |

## Native endpoint

Through the native U-ON API, this operation is `GET /company-office.json` (base URL `https://api.u-on.ru/{key}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-offices.md) for the provider-specific parameters and requirements.

