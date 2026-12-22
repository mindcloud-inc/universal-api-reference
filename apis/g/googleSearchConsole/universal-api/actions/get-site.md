# Google Search Console: Get Site



```
POST https://connect.mindcloud.co/v2/universal/apps/googleSearchConsole/actions/get-site/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Search Console `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSearchConsole/actions/get-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleSearchConsole/actions/get-site/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteUrl` | list<string> | yes | The Search Console property URL to retrieve, such as a URL-prefix property or a sc-domain property. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "permissionLevel": "string",
      "siteUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `permissionLevel` | string | The connected user's permission level for the property. |
| `siteUrl` | string | Search Console property URL. |

## Native endpoint

Through the native Google Search Console API, this operation is `GET sites/:siteUrl` (base URL `https://www.googleapis.com/webmasters/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-site.md) for the provider-specific parameters and requirements.

