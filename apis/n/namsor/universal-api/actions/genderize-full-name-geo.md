# Namsor: Genderize Full Name Geo

Retrieves the likely gender for a full name in Namsor by country.

```
POST https://connect.mindcloud.co/v2/universal/apps/namsor/actions/genderize-full-name-geo/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Namsor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/namsor/actions/genderize-full-name-geo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "countryIso2": "string",
    "fullName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/namsor/actions/genderize-full-name-geo/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "countryIso2": "string",
      "fullName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countryIso2` | string | yes | Two-letter ISO country code. |
| `fullName` | string | yes | Full personal name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "genderScale": 1,
      "id": "string",
      "likelyGender": "string",
      "name": "Ava Chen",
      "probabilityCalibrated": 1,
      "score": 1,
      "script": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `genderScale` | number |  |
| `id` | string |  |
| `likelyGender` | string |  |
| `name` | string |  |
| `probabilityCalibrated` | number |  |
| `score` | number |  |
| `script` | string |  |

## Native endpoint

Through the native Namsor API, this operation is `GET /api2/json/genderFullGeo/:fullName/:countryIso2` (base URL `https://v2.namsor.com/NamSorAPIv2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/genderize-full-name-geo.md) for the provider-specific parameters and requirements.

