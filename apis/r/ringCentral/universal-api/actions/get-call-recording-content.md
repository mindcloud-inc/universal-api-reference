# RingCentral: Get Call Recording Content

Returns media content of a call recording (audio/mpeg or audio/wav)

```
POST https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/get-call-recording-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RingCentral `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/get-call-recording-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "~",
    "recordingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/get-call-recording-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "~",
      "recordingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Internal identifier of the RingCentral account. Default value is "~" to indicate that the account associated with current authorization session should be used. Example: `~`. |
| `recordingId` | string | yes | Internal identifier of a call recording (returned in Call Log) |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contentDisposition` | list<string> | no | Whether the content is expected to be displayed in the browser, or downloaded and saved locally. |
| `contentDispositionFilename` | string | no | The default filename of the file to be downloaded |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentType": "string",
      "contentUri": "string",
      "duration": 1,
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string |  |
| `contentUri` | string |  |
| `duration` | number |  |
| `id` | string |  |

## Native endpoint

Through the native RingCentral API, this operation is `GET restapi/v1.0/account/:accountId/recording/:recordingId/content` (base URL `https://platform.ringcentral.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-call-recording-content.md) for the provider-specific parameters and requirements.

