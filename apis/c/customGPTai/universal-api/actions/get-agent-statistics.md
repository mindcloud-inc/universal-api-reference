# CustomGPT.ai: Get Agent Statistics

Retrieves detailed agent statistics from CustomGPT.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/customGPTai/actions/get-agent-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CustomGPT.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customGPTai/actions/get-agent-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customGPTai/actions/get-agent-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | The project ID of the agent to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "crawlCreditsUsed": 1,
      "pagesCrawled": 1,
      "pagesFound": 1,
      "pagesIndexed": 1,
      "queryCreditsUsed": 1,
      "totalQueries": 1,
      "totalStorageCreditsUsed": 1,
      "totalWordsIndexed": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `crawlCreditsUsed` | number |  |
| `pagesCrawled` | number |  |
| `pagesFound` | number |  |
| `pagesIndexed` | number |  |
| `queryCreditsUsed` | number |  |
| `totalQueries` | number |  |
| `totalStorageCreditsUsed` | number |  |
| `totalWordsIndexed` | number |  |

## Native endpoint

Through the native CustomGPT.ai API, this operation is `GET /projects/:projectId/stats` (base URL `https://app.customgpt.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent-statistics.md) for the provider-specific parameters and requirements.

