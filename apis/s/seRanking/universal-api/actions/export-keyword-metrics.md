# SE Ranking Data: Export keyword metrics

Exports keyword metrics from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/export-keyword-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/export-keyword-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keywords": "string",
    "source": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/export-keyword-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keywords": "string",
      "source": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cols` | string | no | Comma-separated fields to include in the export response. |
| `keywords` | list<string> | yes | List of keywords to export metrics for. |
| `sort` | list<string> | no | Optional sort field (for example: cpc). One of: `competition`, `cpc`, `difficulty`, `volume`. |
| `sortOrder` | list<string> | no | Optional sort order (asc or desc). One of: `asc`, `desc`. |
| `source` | string | yes | Regional database code (for example: us). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "competition": 1,
      "cpc": 1,
      "difficulty": 1,
      "isDataFound": true,
      "keyword": "string",
      "volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `competition` | number |  |
| `cpc` | number |  |
| `difficulty` | number |  |
| `isDataFound` | boolean |  |
| `keyword` | string |  |
| `volume` | number |  |

## Native endpoint

Through the native SE Ranking Data API, this operation is `POST /keywords/export` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-keyword-metrics.md) for the provider-specific parameters and requirements.

