# Shields.io: Generate Dynamic YAML Badge

Retrieves a badge image from YAML data in Shields.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-dynamic-yaml-badge/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shields.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-dynamic-yaml-badge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://raw.githubusercontent.com/badges/shields/master/.github/dependabot.yml",
    "query": "$.version"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-dynamic-yaml-badge/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://raw.githubusercontent.com/badges/shields/master/.github/dependabot.yml",
      "query": "$.version"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL to a YAML document. Default: `https://raw.githubusercontent.com/badges/shields/master/.github/dependabot.yml`. |
| `query` | string | yes | JSONPath expression used to select the badge value. Default: `$.version`. |
| `style` | string | no | Badge style. Supported values include flat, flat-square, plastic, for-the-badge, and social. Default: `flat`. |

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

Through the native Shields.io API, this operation is `GET /badge/dynamic/yaml` (base URL `https://img.shields.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-dynamic-yaml-badge.md) for the provider-specific parameters and requirements.

