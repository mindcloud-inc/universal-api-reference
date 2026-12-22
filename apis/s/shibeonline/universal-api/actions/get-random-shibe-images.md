# Shibe.online: Get Random Shibe Images



```
POST https://connect.mindcloud.co/v2/universal/apps/shibeonline/actions/get-random-shibe-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shibe.online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shibeonline/actions/get-random-shibe-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shibeonline/actions/get-random-shibe-images/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `count` | number | no | Number of images to return (1 through 100). Default: `1`. |
| `urls` | boolean | no | When true, return image URLs; when false, the provider can return non-URL values. Default: `true`. |
| `httpsUrls` | boolean | no | When returning URLs, request HTTPS image URLs. Default: `true`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Shibe.online API returns.

## Native endpoint

Through the native Shibe.online API, this operation is `GET /api/shibes` (base URL `https://shibe.online`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-shibe-images.md) for the provider-specific parameters and requirements.

