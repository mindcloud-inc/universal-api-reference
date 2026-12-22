# Loqate: Geocode UK Location

Geocodes a UK location with Loqate.

```
POST https://connect.mindcloud.co/v2/universal/apps/loqate/actions/geocode-uk-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loqate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/geocode-uk-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "location": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loqate/actions/geocode-uk-location/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "location": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | yes | The UK location to geocode. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accuracy": "string",
      "easting": 1,
      "latitude": 1,
      "location": "string",
      "longitude": 1,
      "northing": 1,
      "osGrid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accuracy` | string |  |
| `easting` | number |  |
| `latitude` | number |  |
| `location` | string |  |
| `longitude` | number |  |
| `northing` | number |  |
| `osGrid` | string |  |

## Native endpoint

Through the native Loqate API, this operation is `GET /Geocoding/UK/Geocode/v2.10/json6.ws` (base URL `https://api.addressy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/geocode-uk-location.md) for the provider-specific parameters and requirements.

