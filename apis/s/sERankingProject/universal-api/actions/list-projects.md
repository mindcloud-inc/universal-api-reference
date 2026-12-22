# SE Ranking Project: List Projects

Retrieves projects from your SE Ranking account.

```
POST https://connect.mindcloud.co/v2/universal/apps/sERankingProject/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Project `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sERankingProject/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sERankingProject/actions/list-projects/run', {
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
      "item": {
        "checkFreq": "string",
        "depth": 1,
        "exactUrl": 1,
        "groupId": 1,
        "guestLink": "https://example.com",
        "id": 1,
        "isActive": 1,
        "keywordCount": 1,
        "matchMode": "string",
        "name": "Ava Chen",
        "subdomainMatch": 1,
        "title": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `item` | object |  |
| `item.checkFreq` | string |  |
| `item.depth` | number |  |
| `item.exactUrl` | number |  |
| `item.groupId` | number |  |
| `item.guestLink` | string |  |
| `item.id` | number |  |
| `item.isActive` | number |  |
| `item.keywordCount` | number |  |
| `item.matchMode` | string |  |
| `item.name` | string |  |
| `item.subdomainMatch` | number |  |
| `item.title` | string |  |

## Native endpoint

Through the native SE Ranking Project API, this operation is `GET /sites` (base URL `https://api4.seranking.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

