# Pling: Get Content Download

Retrieves a content download URL from Pling.

```
POST https://connect.mindcloud.co/v2/universal/apps/pling/actions/get-content-download/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pling/actions/get-content-download/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contentId": "string",
    "itemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pling/actions/get-content-download/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contentId": "string",
      "itemId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contentId` | string | yes | Pling content identifier to download from. |
| `itemId` | string | yes | Download item number for the content entry. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "download_version": "string",
      "downloadlink": "https://example.com",
      "downloadmd5sum": "string",
      "downloadway": "string",
      "mimetype": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `download_version` | string | File version. |
| `downloadlink` | string | Resolved download URL. |
| `downloadmd5sum` | string | File checksum when provided. |
| `downloadway` | string | OCS download method. |
| `mimetype` | string | Download MIME type. |

## Native endpoint

Through the native Pling API, this operation is `GET /content/download/:contentId/:itemId` (base URL `https://api.pling.com/ocs/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-content-download.md) for the provider-specific parameters and requirements.

