# GoSquared: Get Blocked Bots Setting

Retrieves the blocked bots setting from GoSquared.

```
POST https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/get-blocked-bots-setting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoSquared `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/get-blocked-bots-setting/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/get-blocked-bots-setting/run', {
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
      "bots": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bots` | boolean | Whether GoSquared bot blocking is enabled for the site. |

## Native endpoint

Through the native GoSquared API, this operation is `GET account/v1/blocked/bots` (base URL `https://api.gosquared.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-blocked-bots-setting.md) for the provider-specific parameters and requirements.

