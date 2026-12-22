# pixx.io: Download Files

Downloads converted files from your pixx.io workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/download-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pixx.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/download-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/download-files/run', {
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
| `downloadFormatId` | number | no | Download format ID when downloadType is downloadFormat. |
| `downloadType` | string | no | Download type such as original, preview, custom, or downloadFormat. |
| `fileExtension` | string | no | Output file extension for custom conversion. |
| `fileName` | string | no | Output file name. |
| `ids` | number<number> | no | File IDs to convert or download. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobID": 1,
      "omittedFiles": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobID` | number |  |
| `omittedFiles` | array<object> |  |
| `success` | boolean |  |

## Native endpoint

Through the native pixx.io API, this operation is `GET /files/convert` (base URL `https://mindcloudpixx260413.px.media/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-files.md) for the provider-specific parameters and requirements.

