# Wistia: Get Current Account

Retrieves the current Wistia account details.

```
POST https://connect.mindcloud.co/v2/universal/apps/wistia/actions/get-current-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wistia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wistia/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wistia/actions/get-current-account/run', {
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
      "channelCount": 1,
      "folderCount": 1,
      "id": 1,
      "mediaCount": 1,
      "name": "Ava Chen",
      "url": "https://example.com",
      "videoLimit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelCount` | number | The total number of channels in this account |
| `folderCount` | number | The total number of folders in this account |
| `id` | number | Numeric id of the account |
| `mediaCount` | number | The total number of medias in this account |
| `name` | string | Account name |
| `url` | string | Account’s main Wistia URL (e.g. http://brendan.wistia.com) |
| `videoLimit` | number | The account's video limit |

## Native endpoint

Through the native Wistia API, this operation is `GET /modern/account` (base URL `https://api.wistia.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-account.md) for the provider-specific parameters and requirements.

