# Namsor: Name Origin

Retrieves the likely country of origin for a name in Namsor.

```
POST https://connect.mindcloud.co/v2/universal/apps/namsor/actions/name-origin/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Namsor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/namsor/actions/name-origin/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstName": "Ava",
    "lastName": "Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/namsor/actions/name-origin/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstName": "Ava",
      "lastName": "Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `firstName` | string | yes | First name. |
| `lastName` | string | yes | Last name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countriesOriginTop": [
        "string"
      ],
      "countryOrigin": "string",
      "countryOriginAlt": "string",
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "probabilityAltCalibrated": 1,
      "probabilityCalibrated": 1,
      "regionOrigin": "string",
      "score": 1,
      "script": "string",
      "subRegionOrigin": "string",
      "topRegionOrigin": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countriesOriginTop` | array<string> |  |
| `countryOrigin` | string |  |
| `countryOriginAlt` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `lastName` | string |  |
| `probabilityAltCalibrated` | number |  |
| `probabilityCalibrated` | number |  |
| `regionOrigin` | string |  |
| `score` | number |  |
| `script` | string |  |
| `subRegionOrigin` | string |  |
| `topRegionOrigin` | string |  |

## Native endpoint

Through the native Namsor API, this operation is `GET /api2/json/origin/:firstName/:lastName` (base URL `https://v2.namsor.com/NamSorAPIv2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/name-origin.md) for the provider-specific parameters and requirements.

