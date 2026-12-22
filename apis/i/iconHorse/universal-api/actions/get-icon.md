# Icon Horse: Get Icon

Retrieves a website icon from Icon Horse by hostname.

```
POST https://connect.mindcloud.co/v2/universal/apps/iconHorse/actions/get-icon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Icon Horse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iconHorse/actions/get-icon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hostname": "github.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iconHorse/actions/get-icon/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hostname": "github.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hostname` | string | yes | Fully qualified domain name such as github.com, wikipedia.org, or youtube.com. Default: `github.com`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Icon Horse API returns.

## Native endpoint

Through the native Icon Horse API, this operation is `GET /icon/:hostname` (base URL `https://icon.horse`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-icon.md) for the provider-specific parameters and requirements.

