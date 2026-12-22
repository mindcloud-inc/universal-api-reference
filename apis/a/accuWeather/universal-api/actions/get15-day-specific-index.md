# AccuWeather: Get 15 Day Specific Index

Retrieves a 15-day specific index from AccuWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get15-day-specific-index/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get15-day-specific-index/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get15-day-specific-index/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ID` | string | no | Required index ID. |
| `locationKey` | string | no | Required AccuWeather location key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Category": "string",
      "LocalDateTime": "string",
      "Name": "Ava Chen",
      "Value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Category` | string |  |
| `LocalDateTime` | string |  |
| `Name` | string |  |
| `Value` | number |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /indices/v1/daily/15day/:locationKey/:ID` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get15-day-specific-index.md) for the provider-specific parameters and requirements.

