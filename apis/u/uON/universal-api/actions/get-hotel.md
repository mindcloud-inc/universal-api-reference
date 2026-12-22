# U-ON: Get Hotel

Retrieves a hotel record from U-ON.

```
POST https://connect.mindcloud.co/v2/universal/apps/uON/actions/get-hotel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a U-ON `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uON/actions/get-hotel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uON/actions/get-hotel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | id path parameter |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bedroom_count": 1,
      "city": "string",
      "city_id": "string",
      "contacts": "string",
      "country": "string",
      "country_id": "string",
      "exit_hour": "string",
      "guests_count": 1,
      "id": 1,
      "name": "Ava Chen",
      "name_en": "Ava Chen",
      "notice": "string",
      "price": 1,
      "reserve_rules": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bedroom_count` | number | Количество спален / Number of bedrooms |
| `city` | string | Название города / The name of the city |
| `city_id` | string | ID города / ID of the city |
| `contacts` | string | Контактная информация / Contact information |
| `country` | string | Название страны / The name of the country |
| `country_id` | string | ID страны / ID of the country |
| `exit_hour` | string | Час выезда / Check out time |
| `guests_count` | number | Количество гостей / The number of guests |
| `id` | number | ID / ID |
| `name` | string | Название / Name |
| `name_en` | string | Название латиницей / The name in Latin |
| `notice` | string | Примечание / Note |
| `price` | number | Цена за 1 день / Price for 1 day |
| `reserve_rules` | string | Правила бронирования / Booking rules |
| `text` | string | Описание / Description |

## Native endpoint

Through the native U-ON API, this operation is `GET /hotel/{id}.json` (base URL `https://api.u-on.ru/{key}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-hotel.md) for the provider-specific parameters and requirements.

