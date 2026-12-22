# Filestack: Get File Metadata

Retrieves file metadata from Filestack.

```
POST https://connect.mindcloud.co/v2/universal/apps/filestack/actions/get-file-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Filestack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filestack/actions/get-file-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "handle": "DCL5K46FS3OIxb5iuKby"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filestack/actions/get-file-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "handle": "DCL5K46FS3OIxb5iuKby"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `handle` | string | yes | The Filestack file handle, for example itnd50g6QzehEsWjDGij. Default: `zJKAH3U9SP60pyZnyrp4`. Example: `DCL5K46FS3OIxb5iuKby`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filename": "Ava Chen",
      "mimetype": "string",
      "size": 1,
      "uploaded": 1,
      "writeable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filename` | string | The filename returned by Filestack metadata. |
| `mimetype` | string | The file MIME type returned by Filestack metadata. |
| `size` | number | The file size in bytes. |
| `uploaded` | number | Timestamp when the file was uploaded. |
| `writeable` | boolean | Whether the file is writeable. |

## Native endpoint

Through the native Filestack API, this operation is `GET /file/:handle/metadata` (base URL `https://www.filestackapi.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-metadata.md) for the provider-specific parameters and requirements.

