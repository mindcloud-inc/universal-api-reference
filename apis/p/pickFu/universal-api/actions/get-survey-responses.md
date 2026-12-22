# PickFu: Get Survey Responses



```
POST https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/get-survey-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PickFu `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/get-survey-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/get-survey-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    },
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
| `id` | string | yes | Survey GUID. |
| `questionId` | string | no | Filter responses to a specific question GUID. |
| `language` | string | no | Language code for response translations. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chosen_option": "string",
      "clicks": [
        {}
      ],
      "explanation": "string",
      "id": "string",
      "matchup": {},
      "media": "string",
      "media_transcription": "string",
      "question_id": "string",
      "respondent": [
        {}
      ],
      "rounds": [
        {}
      ],
      "score": 1,
      "translation": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chosen_option` | string | Label of the chosen option. |
| `clicks` | array<object> | Click coordinates for click-test questions. |
| `explanation` | string | Written explanation from the respondent. |
| `id` | string | Response ID. |
| `matchup` | object | Head-to-head matchup pairing shown to the respondent. |
| `media` | string | Media URL for screen-recording style responses. |
| `media_transcription` | string | Transcription of recorded media. |
| `question_id` | string | Question GUID for multi-question surveys. |
| `respondent` | array<object> | Respondent demographic traits. |
| `rounds` | array<object> | Tournament rounds for ranked question types. |
| `score` | number | Rating score for rating-style questions. |
| `translation` | string | Translated explanation text. |

## Native endpoint

Through the native PickFu API, this operation is `GET /surveys/[:id]/responses` (base URL `https://api.pickfu.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-survey-responses.md) for the provider-specific parameters and requirements.

