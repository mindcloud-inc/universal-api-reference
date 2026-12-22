# Namsor: Full Name Country

Retrieves the likely country of residence for a full name in Namsor.

```
POST https://connect.mindcloud.co/v2/universal/apps/namsor/actions/full-name-country/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Namsor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/namsor/actions/full-name-country/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "personalNameFull": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/namsor/actions/full-name-country/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "personalNameFull": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `personalNameFull` | string | yes | Full personal name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countriesTop": [
        "string"
      ],
      "country": "string",
      "countryAlt": "string",
      "id": "string",
      "name": "Ava Chen",
      "probabilityAltCalibrated": 1,
      "probabilityCalibrated": 1,
      "region": "string",
      "score": 1,
      "script": "string",
      "subRegion": "string",
      "topRegion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countriesTop` | array<string> |  |
| `country` | string |  |
| `countryAlt` | string |  |
| `id` | string |  |
| `name` | string |  |
| `probabilityAltCalibrated` | number |  |
| `probabilityCalibrated` | number |  |
| `region` | string |  |
| `score` | number |  |
| `script` | string |  |
| `subRegion` | string |  |
| `topRegion` | string |  |

## Native endpoint

Through the native Namsor API, this operation is `GET /api2/json/country/:personalNameFull` (base URL `https://v2.namsor.com/NamSorAPIv2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/full-name-country.md) for the provider-specific parameters and requirements.

