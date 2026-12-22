# HappyScribe: List Transcriptions

Retrieves transcriptions from HappyScribe.

```
POST https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/list-transcriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HappyScribe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/list-transcriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/list-transcriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | string | no | Optional folder ID to scope the list to a folder and its subfolders. |
| `organizationId` | string | yes | Workspace organization ID required by HappyScribe for listing transcriptions. |
| `page` | number | no | Optional page number. |
| `tags` | string | no | Optional list of tags to filter by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {},
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links` | object | Pagination links, including next page when available. |
| `results` | array<object> | Transcription metadata results. |

## Native endpoint

Through the native HappyScribe API, this operation is `GET /transcriptions` (base URL `https://www.happyscribe.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transcriptions.md) for the provider-specific parameters and requirements.

