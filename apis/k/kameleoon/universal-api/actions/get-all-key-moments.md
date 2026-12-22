# Kameleoon: Get all key moments



```
POST https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-key-moments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kameleoon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-key-moments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paramsIo": "page=1, perPage=20"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-key-moments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paramsIo": "page=1, perPage=20"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paramsIo` | string | yes | Required query object documented by Kameleoon for list endpoints. Example: `page=1, perPage=20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audienceTracking": true,
      "conditionDataList": [
        {}
      ],
      "htmlDescription": "string",
      "id": 1,
      "isConditionBlock": true,
      "logicalOperator": "string",
      "name": "Ava Chen",
      "parentId": 1,
      "targetingCondition": {},
      "targetingType": "string",
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audienceTracking` | boolean |  |
| `conditionDataList` | array<object> |  |
| `htmlDescription` | string |  |
| `id` | number |  |
| `isConditionBlock` | boolean |  |
| `logicalOperator` | string |  |
| `name` | string |  |
| `parentId` | number |  |
| `targetingCondition` | object |  |
| `targetingType` | string |  |
| `weight` | number |  |

## Native endpoint

Through the native Kameleoon API, this operation is `GET key-moments` (base URL `https://api.kameleoon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-key-moments.md) for the provider-specific parameters and requirements.

