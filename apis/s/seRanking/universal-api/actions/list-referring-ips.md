# SE Ranking Data: List referring IPs

Retrieves referring IPs from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-referring-ips/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-referring-ips/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-referring-ips/run', {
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
      "ips": [
        {
          "backlinks": 1,
          "dofollowBacklinks": 1,
          "firstSeen": "string",
          "ip": "string",
          "lastVisited": "string",
          "nofollowBacklinks": 1,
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
| `ips` | array<object> | Referring IP rows. |
| `ips[].backlinks` | number |  |
| `ips[].dofollowBacklinks` | number |  |
| `ips[].firstSeen` | string |  |
| `ips[].ip` | string |  |
| `ips[].lastVisited` | string |  |
| `ips[].nofollowBacklinks` | number |  |
| `ips[].refdomains` | number |  |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /backlinks/referring-ips` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-referring-ips.md) for the provider-specific parameters and requirements.

