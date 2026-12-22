# Horoscope: Get Daily Horoscope



```
POST https://connect.mindcloud.co/v2/universal/apps/horoscope/actions/get-daily-horoscope/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Horoscope `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/horoscope/actions/get-daily-horoscope/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sign": "aquarius"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/horoscope/actions/get-daily-horoscope/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sign": "aquarius"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sign` | list<string> | yes | Required zodiac sign: aries through pisces. One of: `aquarius`, `aries`, `cancer`, `capricorn`, `gemini`, `leo`, `libra`, `pisces`, `sagittarius`, `scorpio`, `taurus`, `virgo`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Horoscope payload containing date, period, sign, and horoscope text. |

## Native endpoint

Through the native Horoscope API, this operation is `GET /api/v1/get-horoscope/daily` (base URL `https://freehoroscopeapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-daily-horoscope.md) for the provider-specific parameters and requirements.

