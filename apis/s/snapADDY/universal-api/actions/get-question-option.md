# snapADDY: Get Question Option



```
POST https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/get-question-option/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a snapADDY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/get-question-option/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "questionOptionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/get-question-option/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "questionOptionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `questionOptionId` | string | yes | Question option identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "mappingId": "string",
      "questionId": "string",
      "questionOptionType": 1,
      "sequenceNumber": 1,
      "texts": {},
      "validation": {},
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `mappingId` | string |  |
| `questionId` | string |  |
| `questionOptionType` | number |  |
| `sequenceNumber` | number |  |
| `texts` | object |  |
| `validation` | object |  |
| `value` | string |  |

## Native endpoint

Through the native snapADDY API, this operation is `GET /visitreport/v1/questionOption/:questionOptionId` (base URL `https://api.snapaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-question-option.md) for the provider-specific parameters and requirements.

