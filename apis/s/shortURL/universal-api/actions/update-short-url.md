# Short URL: Update Short URL

Updates an existing short URL in Short URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/shortURL/actions/update-short-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Short URL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortURL/actions/update-short-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "baseDomain": "surl.link",
    "shortUrl": "https://example.com",
    "newLongUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shortURL/actions/update-short-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "baseDomain": "surl.link",
      "shortUrl": "https://example.com",
      "newLongUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `baseDomain` | string | yes | Short URL domain to use for this request. One of: `0`, `1`, `2`, `3`. Default: `surl.link`. |
| `shortUrl` | string | yes | Short URL code to update. |
| `newLongUrl` | string | yes | Updated destination URL. |
| `description` | string | no | Optional updated description. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expiryDate` | date | no | Optional expiration date in YYYY-MM-DD format. |
| `password` | string | no | Optional updated access password. |
| `maxUses` | number | no | Optional maximum number of uses. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string",
      "response": "string",
      "responseCode": "string",
      "shortUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | Additional provider data. |
| `response` | string | Provider response message. |
| `responseCode` | string | Provider response code. |
| `shortUrl` | string | Updated short URL code or full short URL. |

## Native endpoint

Through the native Short URL API, this operation is `GET https://:baseDomain/api/wrapper_api.php` (base URL `https://surl.link`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-short-url.md) for the provider-specific parameters and requirements.

