# HiDrive: List Mail Uploads

Retrieves mail uploads from HiDrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/list-mail-uploads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HiDrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/list-mail-uploads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/list-mail-uploads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | no | Directory path for the mail upload. |
| `pid` | string | no | Directory public ID for the mail upload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "overwrite": true,
      "path": "string",
      "pid": "string",
      "rcpt": "string",
      "reportok": true,
      "reportto": "string",
      "status": "string",
      "subfolder": true,
      "ttl": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `overwrite` | boolean | Whether upload overwrites are enabled. |
| `path` | string | Directory path. |
| `pid` | string | Directory object ID. |
| `rcpt` | string | Mail upload recipient address. |
| `reportok` | boolean | Whether success reports are enabled. |
| `reportto` | string | Report recipient. |
| `status` | string | Mail upload status. |
| `subfolder` | boolean | Whether uploads land in a subfolder. |
| `ttl` | number | Time-to-live in seconds. |

## Native endpoint

Through the native HiDrive API, this operation is `GET /mailupload` (base URL `https://api.hidrive.strato.com/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-mail-uploads.md) for the provider-specific parameters and requirements.

