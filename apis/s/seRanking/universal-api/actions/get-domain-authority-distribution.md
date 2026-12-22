# SE Ranking Data: Get domain authority distribution

Retrieves domain authority distribution from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-domain-authority-distribution/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-domain-authority-distribution/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "seranking.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-domain-authority-distribution/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "seranking.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `target` | string | yes | Target domain or URL to analyze (for example: seranking.com). Example: `seranking.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "histogram": [
        {
          "domainInlinkRank": 1,
          "refdomains": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `histogram` | array<object> | Authority distribution buckets. |
| `histogram[].domainInlinkRank` | number |  |
| `histogram[].refdomains` | number |  |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /backlinks/authority/domain/distribution` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-authority-distribution.md) for the provider-specific parameters and requirements.

