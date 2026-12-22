# Survalyzer: Get Interview



```
POST https://connect.mindcloud.co/v2/universal/apps/survalyzer/actions/get-interview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Survalyzer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/survalyzer/actions/get-interview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tenant": "string",
    "surveyId": 1,
    "interviewId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/survalyzer/actions/get-interview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tenant": "string",
      "surveyId": 1,
      "interviewId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tenant` | string | yes | Tenant code for the interview request. |
| `surveyId` | number | yes | Survey identifier that owns the interview. |
| `interviewId` | string | yes | Interview identifier to read. |
| `loadSurveyDefinition` | boolean | no | Whether to include survey definition in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorCode": "string",
      "errorMessage": "string",
      "isSuccess": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorCode` | string |  |
| `errorMessage` | string |  |
| `isSuccess` | boolean |  |

## Native endpoint

Through the native Survalyzer API, this operation is `POST /publicapi/Interview/v3/ReadInterview` (base URL `https://api.survalyzer-eu.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-interview.md) for the provider-specific parameters and requirements.

