# Codemagic: Get OTA Account Info

Retrieves over-the-air update account information from Codemagic.

```
POST https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-ota-account-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codemagic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-ota-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-ota-account-info/run', {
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
      "status": "string",
      "team_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string |  |
| `team_id` | string |  |

## Native endpoint

Through the native Codemagic API, this operation is `GET /api/v3/over-the-air-updates` (base URL `https://codemagic.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ota-account-info.md) for the provider-specific parameters and requirements.

