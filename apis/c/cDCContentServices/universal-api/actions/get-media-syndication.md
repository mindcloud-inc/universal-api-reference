# CDC Content Services: Get Media Syndication

Retrieves media syndication details from CDC Content Services.

```
POST https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/get-media-syndication/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CDC Content Services `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/get-media-syndication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/get-media-syndication/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaId` | number | yes | CDC media identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stripScripts` | boolean | no | When true, JavaScript is stripped from syndicated results. CDC defaults to true. |
| `stripImages` | boolean | no | When true, images are stripped from syndicated results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "description": "string",
      "mediaId": 1,
      "mediaType": "string",
      "name": "Ava Chen",
      "sourceUrl": "https://example.com",
      "targetUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Syndicated HTML/content. |
| `description` | string | Content description. |
| `mediaId` | number | CDC media identifier. |
| `mediaType` | string | CDC media type. |
| `name` | string | Content title/name. |
| `sourceUrl` | string | Original CDC source URL. |
| `targetUrl` | string | Target URL. |

## Native endpoint

Through the native CDC Content Services API, this operation is `GET /v2/resources/media/[:mediaId]/syndicate` (base URL `https://tools.cdc.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-media-syndication.md) for the provider-specific parameters and requirements.

