# SchoolDigger: Get District

Retrieves a district from SchoolDigger.

```
POST https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/get-district/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SchoolDigger `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/get-district/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/get-district/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Seven-digit SchoolDigger district ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "boundary": {},
      "chronicAbsenteeismRates": [
        {}
      ],
      "districtID": "string",
      "districtName": "Ava Chen",
      "districtYearlyDetails": [
        {}
      ],
      "dropoutRates": [
        {}
      ],
      "finance": [
        {}
      ],
      "graduationRates": [
        {}
      ],
      "phone": "string",
      "rankHistory": [
        {}
      ],
      "testScores": [
        {}
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `boundary` | object |  |
| `chronicAbsenteeismRates` | array<object> |  |
| `districtID` | string |  |
| `districtName` | string |  |
| `districtYearlyDetails` | array<object> |  |
| `dropoutRates` | array<object> |  |
| `finance` | array<object> |  |
| `graduationRates` | array<object> |  |
| `phone` | string |  |
| `rankHistory` | array<object> |  |
| `testScores` | array<object> |  |
| `url` | string |  |

## Native endpoint

Through the native SchoolDigger API, this operation is `GET /districts/:id` (base URL `https://api.schooldigger.com/v2.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-district.md) for the provider-specific parameters and requirements.

