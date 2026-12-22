# Bluebarry: Get Completion Rate

Retrieves completion rate analytics from Bluebarry.

```
POST https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/get-completion-rate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bluebarry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/get-completion-rate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "advisorId": "string",
    "endDate": "2026-05-07T12:00:00.000Z",
    "questionId": "string",
    "startDate": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/get-completion-rate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "advisorId": "string",
      "endDate": "2026-05-07T12:00:00.000Z",
      "questionId": "string",
      "startDate": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `advisorId` | string | yes |  |
| `endDate` | date | yes |  |
| `questionId` | string | yes |  |
| `startDate` | date | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "formattedValue": "string",
      "measureCount": "string",
      "totalCount": "string",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formattedValue` | string |  |
| `measureCount` | string |  |
| `totalCount` | string |  |
| `value` | number |  |

## Native endpoint

Through the native Bluebarry API, this operation is `GET /data/GetCompletionRate(advisorId={advisorId},questionId={questionId},startDate={startDate},endDate={endDate})` (base URL `https://data.bluebarry.ai/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-completion-rate.md) for the provider-specific parameters and requirements.

