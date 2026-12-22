# SE Ranking Data: Get domain subdomains

Retrieves domain subdomains from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-domain-subdomains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-domain-subdomains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "order": "desc",
    "scope": "domain",
    "sort": "traffic",
    "source": "us",
    "target": "seranking.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-domain-subdomains/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "order": "desc",
      "scope": "domain",
      "sort": "traffic",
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
| `order` | list<string> | yes | Sort order: asc or desc. One of: `asc`, `desc`. Example: `desc`. |
| `page` | string | no | Page number for pagination. Example: `1`. |
| `scope` | list<string> | yes | Analysis scope (for example: domain). One of: `base_domain`, `domain`, `exact_url`, `path`, `subdomain`. Example: `domain`. |
| `sort` | list<string> | yes | Sort field (for example: traffic, keywords_count, backlinks_count). One of: `backlinks_count`, `keywords_count`, `traffic`. Example: `traffic`. |
| `source` | string | yes | Regional database code (for example: us). Example: `us`. |
| `target` | string | yes | Target domain or URL (for example: seranking.com). Example: `seranking.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "keywordsCount": 1,
      "priceSum": 1,
      "trafficPercent": 1,
      "trafficSum": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `keywordsCount` | number | Keyword count for the subdomain. |
| `priceSum` | number | Estimated traffic value for the subdomain. |
| `trafficPercent` | number | Traffic share percentage. |
| `trafficSum` | number | Estimated traffic for the subdomain. |
| `url` | string | Subdomain URL. |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /domain/subdomains` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-subdomains.md) for the provider-specific parameters and requirements.

