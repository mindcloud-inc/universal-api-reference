# Vooplayer: List Whitelisted Domains

Retrieves whitelisted domains from your Vooplayer account.

```
POST https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/list-whitelisted-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vooplayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/list-whitelisted-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/list-whitelisted-domains/run', {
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
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | Whitelisted domain. |

## Native endpoint

Through the native Vooplayer API, this operation is `GET /api/user/domain` (base URL `https://api.spotlightr.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-whitelisted-domains.md) for the provider-specific parameters and requirements.

