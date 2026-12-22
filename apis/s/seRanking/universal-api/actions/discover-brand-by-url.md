# SE Ranking Data: Discover brand by URL

Discovers a brand by URL in SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/discover-brand-by-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/discover-brand-by-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scope": "base_domain",
    "source": "us",
    "target": "seranking.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/discover-brand-by-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scope": "base_domain",
      "source": "us",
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
| `scope` | list<string> | yes | Analysis scope (for example: base_domain). One of: `base_domain`, `domain`, `exact_url`, `path`, `subdomain`. Example: `base_domain`. |
| `source` | string | yes | Regional source code (for example: us). Example: `us`. |
| `target` | string | yes | Target domain or URL (for example: seranking.com). Example: `seranking.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brands": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brands` | array<string> | Detected brand names for the target. |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /ai-search/discover-brand` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/discover-brand-by-url.md) for the provider-specific parameters and requirements.

