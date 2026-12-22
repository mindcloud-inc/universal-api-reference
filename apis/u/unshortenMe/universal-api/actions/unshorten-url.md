# Unshorten.Me: Unshorten URL

Retrieves an unshortened destination URL from Unshorten.Me.

```
POST https://connect.mindcloud.co/v2/universal/apps/unshortenMe/actions/unshorten-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unshorten.Me `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unshortenMe/actions/unshorten-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://bit.ly/3DKWm5t"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unshortenMe/actions/unshorten-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://bit.ly/3DKWm5t"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | The shortened URL to resolve, such as a bit.ly or TinyURL link. Example: `https://bit.ly/3DKWm5t`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "shortened_url": "https://example.com",
      "success": true,
      "unshortened_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `shortened_url` | string | The shortened URL that was submitted for resolution. |
| `success` | boolean | Whether Unshorten.Me successfully resolved the submitted URL. |
| `unshortened_url` | string | The resolved destination URL returned by Unshorten.Me. |

## Native endpoint

Through the native Unshorten.Me API, this operation is `GET /api/v2/unshorten` (base URL `https://unshorten.me`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unshorten-url.md) for the provider-specific parameters and requirements.

