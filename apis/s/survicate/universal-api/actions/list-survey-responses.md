# Survicate: List Survey Responses

Retrieves responses for a specific Survicate survey.

```
POST https://connect.mindcloud.co/v2/universal/apps/survicate/actions/list-survey-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Survicate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/survicate/actions/list-survey-responses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/survicate/actions/list-survey-responses/run', {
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
| `surveyId` | string | yes | The unique identifier of the survey containing the responses. |
| `start` | string | no | Include responses collected before this ISO 8601 timestamp with microseconds. |
| `end` | string | no | Include responses collected after this ISO 8601 timestamp with microseconds. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `attributes[]` | array<string> | no | Optional respondent attribute names to include in the response. |
| `filters[]` | array<object> | no | Optional array of Survicate filter objects for narrowing responses. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answers": [
        {}
      ],
      "collectedAt": "2026-05-07T12:00:00.000Z",
      "deviceType": "string",
      "language": "string",
      "operatingSystem": "string",
      "platform": "string",
      "respondent": {
        "attributes": [
          {}
        ],
        "uuid": "string"
      },
      "url": "https://example.com",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answers` | array<object> | Answers submitted in the response. |
| `collectedAt` | date | Timestamp when the response was collected. |
| `deviceType` | string | Type of device used by the respondent. |
| `language` | string | Language shown to the respondent. |
| `operatingSystem` | string | Operating system used by the respondent. |
| `platform` | string | Client platform reported by Survicate. |
| `respondent.attributes` | array<object> | Respondent attributes included with the response. |
| `respondent.uuid` | string | Unique identifier of the respondent. |
| `url` | string | URL where the survey was displayed. |
| `uuid` | string | Unique identifier of the response. |

## Native endpoint

Through the native Survicate API, this operation is `GET /surveys/:survey_id/responses` (base URL `https://data-api.survicate.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-survey-responses.md) for the provider-specific parameters and requirements.

