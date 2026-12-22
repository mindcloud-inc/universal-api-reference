# Smarty-streets: Lookup ZIP Codes By City State

Finds ZIP Codes in Smarty-streets by city and state.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/lookup-zip-codes-by-city-state/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smarty-streets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/lookup-zip-codes-by-city-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "city": "North Pole",
    "state": "AK"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/lookup-zip-codes-by-city-state/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "city": "North Pole",
      "state": "AK"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `city` | string | yes | City name to look up. Default: `North Pole`. Example: `North Pole`. |
| `state` | string | yes | State name or two-letter abbreviation. Default: `AK`. Example: `AK`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cityStates": [
        {}
      ],
      "inputIndex": 1,
      "zipcodes": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cityStates` | array<object> |  |
| `inputIndex` | number |  |
| `zipcodes` | array<object> |  |

## Native endpoint

Through the native Smarty-streets API, this operation is `GET https://us-zipcode.api.smarty.com/lookup` (base URL `https://us-street.api.smarty.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-zip-codes-by-city-state.md) for the provider-specific parameters and requirements.

