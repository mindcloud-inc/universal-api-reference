# Shields.io: Generate Dynamic Regex Badge

Retrieves a badge image from regex-matched text in Shields.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-dynamic-regex-badge/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shields.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-dynamic-regex-badge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://raw.githubusercontent.com/badges/shields/master/README.md",
    "search": "Every (.*?) it serves (?<amount>.*?) images"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-dynamic-regex-badge/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://raw.githubusercontent.com/badges/shields/master/README.md",
      "search": "Every (.*?) it serves (?<amount>.*?) images"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL to a text file to search. Default: `https://raw.githubusercontent.com/badges/shields/master/README.md`. |
| `search` | string | yes | RE2 expression used to extract badge text from the document. Default: `Every (.*?) it serves (?<amount>.*?) images`. |
| `replace` | string | no | Optional replacement string for the regex match. Default: `$<amount>`. |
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

Through the native Shields.io API, this operation is `GET /badge/dynamic/regex` (base URL `https://img.shields.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-dynamic-regex-badge.md) for the provider-specific parameters and requirements.

