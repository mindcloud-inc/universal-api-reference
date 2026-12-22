# Samply: Request File Upload



```
POST https://connect.mindcloud.co/v2/universal/apps/samply/actions/request-file-upload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Samply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/samply/actions/request-file-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/samply/actions/request-file-upload/run', {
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
| `projectid` | string | no | The Samply project id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "boxid": "string",
      "contentType": "string",
      "metadata": {},
      "stackid": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `boxid` | string |  |
| `contentType` | string |  |
| `metadata` | object |  |
| `stackid` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Samply API, this operation is `POST /projects/:projectid/files` (base URL `https://samply.app/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/request-file-upload.md) for the provider-specific parameters and requirements.

