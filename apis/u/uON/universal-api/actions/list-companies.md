# U-ON: List Companies

Retrieves company records stored in U-ON.

```
POST https://connect.mindcloud.co/v2/universal/apps/uON/actions/list-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a U-ON `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uON/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uON/actions/list-companies/run', {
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
      "address_p": "string",
      "address_u": "string",
      "city": "string",
      "fullname": "Ava Chen",
      "id": 1,
      "inn": "string",
      "kpp": "string",
      "name": "Ava Chen",
      "name_rus": "Ava Chen",
      "phones": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address_p` | string | Фактический адрес / Build address |
| `address_u` | string | Юридический адрес / Company address |
| `city` | string | Город / City |
| `fullname` | string | Название полное / Full name |
| `id` | number | ID / ID |
| `inn` | string | ИНН / INN |
| `kpp` | string | КПП / Bank KPP |
| `name` | string | Название / Name |
| `name_rus` | string | Название (ru) / Name (ru) |
| `phones` | string | Телефоны / Phones |

## Native endpoint

Through the native U-ON API, this operation is `GET /company.json` (base URL `https://api.u-on.ru/{key}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-companies.md) for the provider-specific parameters and requirements.

