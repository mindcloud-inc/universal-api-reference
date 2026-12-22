# QuestionPro Surveys: Get Responses



```
POST https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuestionPro Surveys `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "1234567"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "1234567"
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
| `surveyId` | number | yes | The QuestionPro survey ID. Example: `1234567`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "browser": "string",
      "currentInset": "string",
      "customVariables": {},
      "dataQuality": "string",
      "dataQualityScore": 1,
      "duplicate": true,
      "externalReference": "string",
      "language": "string",
      "location": {},
      "operatingSystem": "string",
      "osDeviceType": "string",
      "responseID": 1,
      "responseSet": [
        {}
      ],
      "responseStatus": "string",
      "surveyID": 1,
      "surveyName": "Ava Chen",
      "timestamp": "string",
      "timeTaken": 1,
      "utctimestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browser` | string |  |
| `currentInset` | string |  |
| `customVariables` | object |  |
| `dataQuality` | string |  |
| `dataQualityScore` | number |  |
| `duplicate` | boolean |  |
| `externalReference` | string |  |
| `language` | string |  |
| `location` | object |  |
| `operatingSystem` | string |  |
| `osDeviceType` | string |  |
| `responseID` | number |  |
| `responseSet` | array<object> |  |
| `responseStatus` | string |  |
| `surveyID` | number |  |
| `surveyName` | string |  |
| `timestamp` | string |  |
| `timeTaken` | number |  |
| `utctimestamp` | number |  |

## Native endpoint

Through the native QuestionPro Surveys API, this operation is `GET surveys/:surveyId/responses` (base URL `https://api.questionpro.com/a/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-responses.md) for the provider-specific parameters and requirements.

