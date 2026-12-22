# Storyblok: Get Signed Asset URL

Retrieves a signed URL for a private Storyblok asset.

```
POST https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-signed-asset-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storyblok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-signed-asset-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filename": "https://a.storyblok.com/f/88751/600x400/sample.png"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-signed-asset-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filename": "https://a.storyblok.com/f/88751/600x400/sample.png"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filename` | string | yes | The Storyblok asset URL to sign. Default: `https://a.storyblok.com/f/88751/600x400/sample.png`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asset": {
        "filename": "Ava Chen",
        "signed_url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asset` | object | The asset response. |
| `asset.filename` | string | The requested asset filename. |
| `asset.signed_url` | string | The signed asset URL. |

## Native endpoint

Through the native Storyblok API, this operation is `GET /assets/me` (base URL `https://api.storyblok.com/v2/cdn`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signed-asset-url.md) for the provider-specific parameters and requirements.

