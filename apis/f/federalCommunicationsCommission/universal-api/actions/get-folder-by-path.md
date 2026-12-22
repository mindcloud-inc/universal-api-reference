# Federal Communications Commission: Get Folder by Path

Retrieves an FCC OPIF folder by path.

```
POST https://connect.mindcloud.co/v2/universal/apps/federalCommunicationsCommission/actions/get-folder-by-path/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Federal Communications Commission `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/federalCommunicationsCommission/actions/get-folder-by-path/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/federalCommunicationsCommission/actions/get-folder-by-path/run', {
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
| `entityId` | string | no | Unique entity ID. |
| `folderPath` | string | no | Complete folder path. |
| `format` | string | no | Response format. FCC documents json, jsonp, xml. |
| `sourceService` | string | no | Source service code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "folder": {},
      "status": "string",
      "statusCode": 1,
      "statusMessage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folder` | object | Folder details. |
| `status` | string | FCC Manager response status. |
| `statusCode` | number | FCC Manager response status code. |
| `statusMessage` | string | FCC Manager response message. |

## Native endpoint

Through the native Federal Communications Commission API, this operation is `GET /api/manager/folder/path.{format}` (base URL `https://publicfiles.fcc.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-folder-by-path.md) for the provider-specific parameters and requirements.

