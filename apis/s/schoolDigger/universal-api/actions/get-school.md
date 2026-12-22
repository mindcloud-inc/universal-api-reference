# SchoolDigger: Get School

Retrieves a school from SchoolDigger.

```
POST https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/get-school/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SchoolDigger `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/get-school/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/get-school/run', {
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
| `id` | string | yes | Twelve-digit SchoolDigger school ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "chronicAbsenteeismRates": [
        {}
      ],
      "district": {},
      "dropoutRates": [
        {}
      ],
      "finance": [
        {}
      ],
      "graduationRates": [
        {}
      ],
      "locale": "string",
      "phone": "string",
      "rankHistory": [
        {}
      ],
      "reviews": [
        {}
      ],
      "schoolid": "string",
      "schoolLevel": "string",
      "schoolName": "Ava Chen",
      "schoolYearlyDetails": [
        {}
      ],
      "testScores": [
        {}
      ],
      "urlSchoolDigger": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `chronicAbsenteeismRates` | array<object> |  |
| `district` | object |  |
| `dropoutRates` | array<object> |  |
| `finance` | array<object> |  |
| `graduationRates` | array<object> |  |
| `locale` | string |  |
| `phone` | string |  |
| `rankHistory` | array<object> |  |
| `reviews` | array<object> |  |
| `schoolid` | string |  |
| `schoolLevel` | string |  |
| `schoolName` | string |  |
| `schoolYearlyDetails` | array<object> |  |
| `testScores` | array<object> |  |
| `urlSchoolDigger` | string |  |

## Native endpoint

Through the native SchoolDigger API, this operation is `GET /schools/:id` (base URL `https://api.schooldigger.com/v2.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-school.md) for the provider-specific parameters and requirements.

