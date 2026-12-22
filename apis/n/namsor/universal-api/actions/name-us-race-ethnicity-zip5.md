# Namsor: Name US Race Ethnicity ZIP5

Retrieves likely US race and ethnicity for a name in Namsor by ZIP5.

```
POST https://connect.mindcloud.co/v2/universal/apps/namsor/actions/name-us-race-ethnicity-zip5/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Namsor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/namsor/actions/name-us-race-ethnicity-zip5/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstName": "Ava",
    "lastName": "Chen",
    "zip5Code": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/namsor/actions/name-us-race-ethnicity-zip5/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstName": "Ava",
      "lastName": "Chen",
      "zip5Code": "string"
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
| `zip5Code` | string | yes | 5-digit ZIP code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "probabilityAltCalibrated": 1,
      "probabilityCalibrated": 1,
      "raceEthnicitiesTop": [
        "string"
      ],
      "raceEthnicity": "string",
      "raceEthnicityAlt": "string",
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
| `firstName` | string |  |
| `id` | string |  |
| `lastName` | string |  |
| `probabilityAltCalibrated` | number |  |
| `probabilityCalibrated` | number |  |
| `raceEthnicitiesTop` | array<string> |  |
| `raceEthnicity` | string |  |
| `raceEthnicityAlt` | string |  |
| `score` | number |  |
| `script` | string |  |

## Native endpoint

Through the native Namsor API, this operation is `GET /api2/json/usRaceEthnicityZIP5/:firstName/:lastName/:zip5Code` (base URL `https://v2.namsor.com/NamSorAPIv2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/name-us-race-ethnicity-zip5.md) for the provider-specific parameters and requirements.

