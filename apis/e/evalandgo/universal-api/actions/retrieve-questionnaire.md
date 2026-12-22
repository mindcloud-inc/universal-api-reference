# Evalandgo: Retrieve Questionnaire

Retrieves a questionnaire from Evalandgo.

```
POST https://connect.mindcloud.co/v2/universal/apps/evalandgo/actions/retrieve-questionnaire/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evalandgo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evalandgo/actions/retrieve-questionnaire/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evalandgo/actions/retrieve-questionnaire/run', {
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
| `id` | string | yes | Questionnaire identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@context": "string",
      "@id": "string",
      "@type": "string",
      "active": true,
      "createAt": "string",
      "endDateTime": {},
      "id": 1,
      "label": {},
      "name": "Ava Chen",
      "nonStartedRespondentsCount": 1,
      "numberRespondent": 1,
      "questionnaireUrl": "https://example.com",
      "questions": [
        {
          "@id": "string",
          "@type": "string",
          "id": 1,
          "label": "string",
          "position": 1
        }
      ],
      "startDateTime": {},
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@context` | string |  |
| `@id` | string |  |
| `@type` | string |  |
| `active` | boolean |  |
| `createAt` | string |  |
| `endDateTime` | object |  |
| `id` | number |  |
| `label` | object |  |
| `name` | string |  |
| `nonStartedRespondentsCount` | number |  |
| `numberRespondent` | number |  |
| `questionnaireUrl` | string |  |
| `questions[].@id` | string |  |
| `questions[].@type` | string |  |
| `questions[].id` | number |  |
| `questions[].label` | string |  |
| `questions[].position` | number |  |
| `startDateTime` | object |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Evalandgo API, this operation is `GET /api/v3/questionnaires/:id` (base URL `https://app.evalandgo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-questionnaire.md) for the provider-specific parameters and requirements.

