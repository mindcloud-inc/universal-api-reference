# ITM Platform: Search Programs



```
POST https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/search-programs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ITM Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/search-programs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/search-programs/run', {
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
      "accountId": 1,
      "endDate": "string",
      "id": 1,
      "languageId": 1,
      "name": "Ava Chen",
      "no": "string",
      "startDate": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `endDate` | string |  |
| `id` | number |  |
| `languageId` | number |  |
| `name` | string |  |
| `no` | string |  |
| `startDate` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native ITM Platform API, this operation is `POST /v2/programs/search` (base URL `https://api.itmplatform.com/{{credentials.company}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-programs.md) for the provider-specific parameters and requirements.

