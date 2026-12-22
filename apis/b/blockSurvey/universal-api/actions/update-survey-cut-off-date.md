# BlockSurvey: Update Survey Cut Off Date

Updates a survey cut off date in BlockSurvey.

```
POST https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/update-survey-cut-off-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlockSurvey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/update-survey-cut-off-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "string",
    "cutOffDateFlag": true,
    "cutOffDate": 1,
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/update-survey-cut-off-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "string",
      "cutOffDateFlag": true,
      "cutOffDate": 1,
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | string | yes | The ID of the survey. |
| `cutOffDateFlag` | boolean | yes | Flag to set the cut-off date. |
| `cutOffDate` | number | yes | The cut-off date in timestamp format. |
| `teamId` | string | yes | The team ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `status` | string |  |

## Native endpoint

Through the native BlockSurvey API, this operation is `POST /v1/survey/cut_off_date` (base URL `https://api3.blocksurvey.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-survey-cut-off-date.md) for the provider-specific parameters and requirements.

