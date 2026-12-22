# SE Ranking Data: Get all found links

Retrieves all found links from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-all-found-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-all-found-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "auditId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-all-found-links/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "auditId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `auditId` | list<string> | yes | Audit identifier. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "alt": "string",
          "anchorType": "string",
          "id": "string",
          "nofollow": "string",
          "sourceNoindex": "string",
          "sourceUrl": "https://example.com",
          "status": "string",
          "title": "string",
          "type": "string",
          "url": "https://example.com"
        }
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> |  |
| `items[].alt` | string |  |
| `items[].anchorType` | string |  |
| `items[].id` | string |  |
| `items[].nofollow` | string |  |
| `items[].sourceNoindex` | string |  |
| `items[].sourceUrl` | string |  |
| `items[].status` | string |  |
| `items[].title` | string |  |
| `items[].type` | string |  |
| `items[].url` | string |  |
| `total` | number |  |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /site-audit/audits/links` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-found-links.md) for the provider-specific parameters and requirements.

