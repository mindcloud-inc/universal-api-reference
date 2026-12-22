# ZeroBounce: Bulk Domain Search File Status

Retrieves a bulk domain search file status from ZeroBounce.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeroBounce/actions/bulk-domain-search-file-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZeroBounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeroBounce/actions/bulk-domain-search-file-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeroBounce/actions/bulk-domain-search-file-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completePercentage": "string",
      "errorReason": "string",
      "fileId": "string",
      "fileName": "Ava Chen",
      "fileStatus": "string",
      "returnUrl": "https://example.com",
      "uploadDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completePercentage` | string | Completion percentage returned by ZeroBounce. |
| `errorReason` | string | Provider error reason when processing fails. |
| `fileId` | string | ZeroBounce file identifier. |
| `fileName` | string | Original uploaded file name. |
| `fileStatus` | string | Processing status for the bulk domain search file. |
| `returnUrl` | string | Configured callback URL when present. |
| `uploadDate` | date | Timestamp when ZeroBounce received the file. |

## Native endpoint

Through the native ZeroBounce API, this operation is `GET https://bulkapi.zerobounce.net/domain-search/filestatus` (base URL `https://api.zerobounce.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-domain-search-file-status.md) for the provider-specific parameters and requirements.

