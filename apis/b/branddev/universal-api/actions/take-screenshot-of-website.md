# Brand.dev: Take Screenshot of Website

Retrieves a website screenshot from Brand.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/take-screenshot-of-website/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/take-screenshot-of-website/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/take-screenshot-of-website/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain name to take a screenshot of. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "domain": "string",
      "screenshot": "string",
      "screenshotType": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `domain` | string |  |
| `screenshot` | string |  |
| `screenshotType` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Brand.dev API, this operation is `GET /brand/screenshot` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/take-screenshot-of-website.md) for the provider-specific parameters and requirements.

