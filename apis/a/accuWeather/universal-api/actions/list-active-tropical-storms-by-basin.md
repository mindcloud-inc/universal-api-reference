# AccuWeather: List Active Tropical Storms By Basin

Lists active tropical storms in AccuWeather by basin.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/list-active-tropical-storms-by-basin/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/list-active-tropical-storms-by-basin/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "basin": "AL"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/list-active-tropical-storms-by-basin/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "basin": "AL"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `basin` | string | yes | Required tropical basin code. Default: `AL`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Basin": "string",
      "GovernmentID": 1,
      "Name": "Ava Chen",
      "Year": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Basin` | string |  |
| `GovernmentID` | number |  |
| `Name` | string |  |
| `Year` | number |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /tropical/v1/gov/storms/active/:basin` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-tropical-storms-by-basin.md) for the provider-specific parameters and requirements.

