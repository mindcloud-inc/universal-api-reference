# Shields.io: Generate Static Badge

Retrieves a custom static badge image from Shields.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-static-badge/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shields.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-static-badge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "badgeContent": "build-passing-brightgreen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-static-badge/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "badgeContent": "build-passing-brightgreen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `badgeContent` | string | yes | Path content for the badge, encoded as label-message-color or message-color separated by dashes. Default: `build-passing-brightgreen`. |
| `style` | string | no | Badge style. Supported values include flat, flat-square, plastic, for-the-badge, and social. Default: `flat`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `logo` | string | no | Simple Icons slug for an optional badge logo. |
| `label` | string | no | Override the badge left-side label text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | Raw SVG image bytes returned by Shields.io. |
| `type` | string | Raw response object type, usually Buffer for badge image data. |

## Native endpoint

Through the native Shields.io API, this operation is `GET /badge/:badgeContent` (base URL `https://img.shields.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-static-badge.md) for the provider-specific parameters and requirements.

