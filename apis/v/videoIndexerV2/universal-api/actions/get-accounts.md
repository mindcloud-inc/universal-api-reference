# Video Indexer (V2): Get Accounts

Retrieves accounts from Video Indexer (V2).

```
POST https://connect.mindcloud.co/v2/universal/apps/videoIndexerV2/actions/get-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Video Indexer (V2) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/videoIndexerV2/actions/get-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/videoIndexerV2/actions/get-accounts/run', {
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
      "accessToken": {},
      "accountType": "string",
      "id": "string",
      "location": "string",
      "moveToArmStartedDate": "string",
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessToken` | object |  |
| `accountType` | string |  |
| `id` | string |  |
| `location` | string |  |
| `moveToArmStartedDate` | string |  |
| `name` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Video Indexer (V2) API, this operation is `GET /Auth/trial/Accounts` (base URL `https://api.videoindexer.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-accounts.md) for the provider-specific parameters and requirements.

