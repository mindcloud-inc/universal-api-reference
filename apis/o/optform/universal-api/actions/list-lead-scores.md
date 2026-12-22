# Optform: List Lead Scores

Retrieves lead scores from Optform.

```
POST https://connect.mindcloud.co/v2/universal/apps/optform/actions/list-lead-scores/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Optform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optform/actions/list-lead-scores/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optform/actions/list-lead-scores/run', {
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
      "accountId": "string",
      "contactId": "string",
      "formId": "string",
      "id": 1,
      "questions": 1,
      "score": 1,
      "totalScore": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `contactId` | string |  |
| `formId` | string |  |
| `id` | number |  |
| `questions` | number |  |
| `score` | number |  |
| `totalScore` | number |  |

## Native endpoint

Through the native Optform API, this operation is `GET /data/api/score` (base URL `https://optform.azure-api.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lead-scores.md) for the provider-specific parameters and requirements.

