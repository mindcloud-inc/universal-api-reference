# Simplesat: List Questions

Retrieves questions from Simplesat.

```
POST https://connect.mindcloud.co/v2/universal/apps/simplesat/actions/list-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simplesat `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplesat/actions/list-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simplesat/actions/list-questions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageSize` | number | no | The number of questions to return per page |
| `page` | number | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | number | no | Filter questions by survey ID |
| `metric` | string | no | Filter questions by metric |

## Response

```json
{
  "success": true,
  "data": [
    {
      "choices": [
        "string"
      ],
      "id": 1,
      "metric": "string",
      "order": 1,
      "rating_scale": true,
      "required": true,
      "rules": [
        {}
      ],
      "survey": {},
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `choices` | array<string> |  |
| `id` | number |  |
| `metric` | string |  |
| `order` | number |  |
| `rating_scale` | boolean |  |
| `required` | boolean |  |
| `rules` | array<object> |  |
| `survey` | object |  |
| `text` | string |  |

## Native endpoint

Through the native Simplesat API, this operation is `GET /api/v1/questions` (base URL `https://api.simplesat.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-questions.md) for the provider-specific parameters and requirements.

