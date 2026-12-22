# Zubie: Update Account Settings

Updates account settings in Zubie.

```
POST https://connect.mindcloud.co/v2/universal/apps/zubie/actions/update-account-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zubie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zubie/actions/update-account-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zubie/actions/update-account-settings/run', {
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
      "city": "string",
      "external_id": "string",
      "key": "string",
      "nickname": "Ava Chen",
      "state": "string",
      "street": "string",
      "updated": "string",
      "zipcode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `external_id` | string |  |
| `key` | string |  |
| `nickname` | string |  |
| `state` | string |  |
| `street` | string |  |
| `updated` | string |  |
| `zipcode` | string |  |

## Native endpoint

Through the native Zubie API, this operation is `POST /account` (base URL `https://api.zubiecar.com/api/v2/zinc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-account-settings.md) for the provider-specific parameters and requirements.

