# snapADDY: Get Question



```
POST https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/get-question/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a snapADDY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/get-question/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "questionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/get-question/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "questionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `questionId` | string | yes | Question identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "column": 1,
      "groupId": "string",
      "id": "string",
      "mappingId": "string",
      "questionType": 1,
      "sequenceNumber": 1,
      "settings": {},
      "texts": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `column` | number |  |
| `groupId` | string |  |
| `id` | string |  |
| `mappingId` | string |  |
| `questionType` | number |  |
| `sequenceNumber` | number |  |
| `settings` | object |  |
| `texts` | object |  |

## Native endpoint

Through the native snapADDY API, this operation is `GET /visitreport/v1/question/:questionId` (base URL `https://api.snapaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-question.md) for the provider-specific parameters and requirements.

