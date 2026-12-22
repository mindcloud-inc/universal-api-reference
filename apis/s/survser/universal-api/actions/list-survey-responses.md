# Survser: List Survey Responses



```
POST https://connect.mindcloud.co/v2/universal/apps/survser/actions/list-survey-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Survser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/survser/actions/list-survey-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/survser/actions/list-survey-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | string | yes | The Survser survey ID. Survser docs say you can find it in the survey insights URL `survser.com/surveys/<id>/insights`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "anonIdentifier": "string",
      "complete": true,
      "createdAt": "string",
      "id": "string",
      "responses": [
        {}
      ],
      "survey": "string",
      "updatedAt": "string",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `anonIdentifier` | string | Anonymous respondent identifier when present. |
| `complete` | boolean | Whether the survey response was completed. |
| `createdAt` | string | When the response was created. |
| `id` | string | The response ID. |
| `responses` | array<object> | The per-question answers included in the response. |
| `survey` | string | The related survey ID. |
| `updatedAt` | string | When the response was last updated. |
| `user` | object | Tracked user metadata when present. |

## Native endpoint

Through the native Survser API, this operation is `GET /response/list` (base URL `https://survser.com/api/public/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-survey-responses.md) for the provider-specific parameters and requirements.

