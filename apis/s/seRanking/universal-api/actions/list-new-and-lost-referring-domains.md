# SE Ranking Data: List new and lost referring domains

Retrieves new and lost referring domains from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-new-and-lost-referring-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-new-and-lost-referring-domains/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-new-and-lost-referring-domains/run', {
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
      "newLostRefdomains": [
        {
          "backlinks": 1,
          "dofollowBacklinks": 1,
          "domainInlinkRank": 1,
          "firstSeen": "string",
          "newLostDate": "string",
          "newLostType": "string",
          "refdomain": "string"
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
| `newLostRefdomains` | array<object> | New/lost referring domain rows. |
| `newLostRefdomains[].backlinks` | number |  |
| `newLostRefdomains[].dofollowBacklinks` | number |  |
| `newLostRefdomains[].domainInlinkRank` | number |  |
| `newLostRefdomains[].firstSeen` | string |  |
| `newLostRefdomains[].newLostDate` | string |  |
| `newLostRefdomains[].newLostType` | string |  |
| `newLostRefdomains[].refdomain` | string |  |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /backlinks/refdomains/history` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-new-and-lost-referring-domains.md) for the provider-specific parameters and requirements.

