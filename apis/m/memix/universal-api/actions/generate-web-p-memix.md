# Memix: Generate WebP Memix

Retrieves a generated WebP from Memix.

```
POST https://connect.mindcloud.co/v2/universal/apps/memix/actions/generate-web-p-memix/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Memix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memix/actions/generate-web-p-memix/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "template_slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/memix/actions/generate-web-p-memix/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "template_slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `template_slug` | string | yes | Memix template slug. |
| `text` | string | no | Text rendered into the generated Memix when the template supports it. |
| `image_url` | string | no | Source image URL used when the template supports image input. |
| `image_id` | string | no | Memix image identifier used when the template supports image input. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `watermark_align` | list | no | Optional watermark alignment for the generated Memix. One of: `0`, `1`. |
| `duration` | number | no | Optional output duration in seconds when supported. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Memix API returns.

## Native endpoint

Through the native Memix API, this operation is `GET /memix-:template_slug.webp` (base URL `https://api.memix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-web-p-memix.md) for the provider-specific parameters and requirements.

