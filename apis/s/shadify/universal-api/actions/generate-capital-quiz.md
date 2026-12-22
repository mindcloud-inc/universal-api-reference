# Shadify: Generate Capital Quiz

Retrieves a capital quiz from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-capital-quiz/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-capital-quiz/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-capital-quiz/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variants` | number | no | Optional number of answer variants from 2 to 6. Default is 4. Default: `4`. |
| `amount` | number | no | Optional number of unique quizzes from 1 to 20. Default is 1. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answer": "string",
      "country": "string",
      "flag": "string",
      "variants": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer` | string | Correct capital answer. |
| `country` | string | Country to guess the capital for. |
| `flag` | string | Flag image URL. |
| `variants` | array<string> | Answer variants. |

## Native endpoint

Through the native Shadify API, this operation is `GET /countries/capital-quiz` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-capital-quiz.md) for the provider-specific parameters and requirements.

