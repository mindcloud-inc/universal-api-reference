# Informizely: Get Survey Stats



```
POST https://connect.mindcloud.co/v2/universal/apps/informizely/actions/get-survey-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Informizely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/informizely/actions/get-survey-stats/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/informizely/actions/get-survey-stats/run', {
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
| `surveyId` | string | yes | The ID of the survey whose statistics you want to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "FirstEventTime": "2026-05-07T12:00:00.000Z",
      "LastEventTime": "2026-05-07T12:00:00.000Z",
      "NrCompleted": 1,
      "NrDeleted": 1,
      "NrEmptyClosedExplicit": 1,
      "NrEmptyClosedImplicit": 1,
      "NrEmptyCompleted": 1,
      "NrOpened": 1,
      "NrResponses": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `FirstEventTime` | date | The timestamp of the first recorded survey event. |
| `LastEventTime` | date | The timestamp of the last recorded survey event. |
| `NrCompleted` | number | The number of completed non-empty responses. |
| `NrDeleted` | number | The number of deleted responses. |
| `NrEmptyClosedExplicit` | number | The number of explicit closes without answers. |
| `NrEmptyClosedImplicit` | number | The number of implicit closes without answers. |
| `NrEmptyCompleted` | number | The number of empty completed responses. |
| `NrOpened` | number | The number of times the survey was displayed. |
| `NrResponses` | number | The total number of non-empty responses. |

## Native endpoint

Through the native Informizely API, this operation is `GET /stats` (base URL `https://api.informizely.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-survey-stats.md) for the provider-specific parameters and requirements.

