# MillionVerifier: Download Verification Report

Downloads a verification report from MillionVerifier.

```
POST https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/download-verification-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MillionVerifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/download-verification-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": 1,
    "filter": "all"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/download-verification-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": 1,
      "filter": "all"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | number | yes | The ID of the uploaded file. |
| `filter` | string | yes | Report filter preset. Default: `all`. Example: `all`. |
| `statuses` | string | no | Comma-separated statuses to include when filter is custom. Example: `ok,invalid`. |
| `free` | string | no | Whether to include only free or non-free domains when filter is custom. Example: `1`. |
| `role` | string | no | Whether to include only role or non-role emails when filter is custom. Example: `0`. |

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
| `data[]` | number |  |
| `type` | string |  |

## Native endpoint

Through the native MillionVerifier API, this operation is `GET https://bulkapi.millionverifier.com/bulkapi/v2/download` (base URL `https://api.millionverifier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-verification-report.md) for the provider-specific parameters and requirements.

