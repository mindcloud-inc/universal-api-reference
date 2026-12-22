# PrintNode: Get Latest Client Download

Retrieves the latest client download from PrintNode by operating system.

```
POST https://connect.mindcloud.co/v2/universal/apps/printNode/actions/get-latest-client-download/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PrintNode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printNode/actions/get-latest-client-download/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "operatingSystem": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printNode/actions/get-latest-client-download/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "operatingSystem": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `operatingSystem` | string | yes | Operating system token from the PrintNode download docs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "edition": "string",
      "filename": "Ava Chen",
      "filesize": 1,
      "releaseTimestamp": "2026-05-07T12:00:00.000Z",
      "sha1": "string",
      "url": "https://example.com",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `edition` | string | PrintNode client edition name. |
| `filename` | string | Download filename. |
| `filesize` | number | Download file size in bytes. |
| `releaseTimestamp` | date | Release timestamp for the latest client build. |
| `sha1` | string | SHA1 digest of the latest client build. |
| `url` | string | Latest client download URL returned by PrintNode. |
| `version` | string | Client version. |

## Native endpoint

Through the native PrintNode API, this operation is `GET /download/client/:operatingSystem` (base URL `https://api.printnode.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-latest-client-download.md) for the provider-specific parameters and requirements.

