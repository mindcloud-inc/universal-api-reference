# AccuWeather: Get Location By Key

Retrieves a location from AccuWeather by key.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-location-by-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-location-by-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationKey": "349727"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-location-by-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationKey": "349727"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationKey` | string | yes | Required AccuWeather location key. Default: `349727`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AdministrativeArea": {
        "ID": "string",
        "LocalizedName": "Ava Chen"
      },
      "Country": {
        "ID": "string",
        "LocalizedName": "Ava Chen"
      },
      "EnglishName": "Ava Chen",
      "GeoPosition": {
        "Latitude": 1,
        "Longitude": 1
      },
      "Key": "string",
      "LocalizedName": "Ava Chen",
      "Rank": 1,
      "TimeZone": {
        "Code": "string"
      },
      "Type": "string",
      "Version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AdministrativeArea.ID` | string |  |
| `AdministrativeArea.LocalizedName` | string |  |
| `Country.ID` | string |  |
| `Country.LocalizedName` | string |  |
| `EnglishName` | string |  |
| `GeoPosition.Latitude` | number |  |
| `GeoPosition.Longitude` | number |  |
| `Key` | string |  |
| `LocalizedName` | string |  |
| `Rank` | number |  |
| `TimeZone.Code` | string |  |
| `Type` | string |  |
| `Version` | number |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /locations/v1/:locationKey` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-location-by-key.md) for the provider-specific parameters and requirements.

