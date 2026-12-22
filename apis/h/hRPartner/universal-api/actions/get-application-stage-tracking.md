# HR Partner: Get Application Stage Tracking



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-application-stage-tracking/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-application-stage-tracking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-application-stage-tracking/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "applicantEmail": "ava@example.com",
      "applicantFirstNames": "Ava",
      "applicantFullName": "Ava Chen",
      "applicantId": "string",
      "applicantLastName": "Chen",
      "changedAt": "2026-05-07T12:00:00.000Z",
      "fromStage": "string",
      "id": 1,
      "jobId": "string",
      "jobTitle": "string",
      "toStage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicantEmail` | string |  |
| `applicantFirstNames` | string |  |
| `applicantFullName` | string |  |
| `applicantId` | string |  |
| `applicantLastName` | string |  |
| `changedAt` | date |  |
| `fromStage` | string |  |
| `id` | number |  |
| `jobId` | string |  |
| `jobTitle` | string |  |
| `toStage` | string |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /stage/track` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-application-stage-tracking.md) for the provider-specific parameters and requirements.

