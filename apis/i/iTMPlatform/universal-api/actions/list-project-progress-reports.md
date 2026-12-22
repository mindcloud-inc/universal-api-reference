# ITM Platform: List Project Progress Reports



```
POST https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/list-project-progress-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ITM Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/list-project-progress-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/list-project-progress-reports/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The ITM Platform project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assessment": {},
      "createdBy": {},
      "detailDescription": "string",
      "percentageCompleted": 1,
      "projectId": 1,
      "projectProgressId": 1,
      "reportDate": "string",
      "shortDescription": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assessment` | object |  |
| `createdBy` | object |  |
| `detailDescription` | string |  |
| `percentageCompleted` | number |  |
| `projectId` | number |  |
| `projectProgressId` | number |  |
| `reportDate` | string |  |
| `shortDescription` | string |  |

## Native endpoint

Through the native ITM Platform API, this operation is `GET /project/{ProjectId}/progress/` (base URL `https://api.itmplatform.com/{{credentials.company}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-progress-reports.md) for the provider-specific parameters and requirements.

