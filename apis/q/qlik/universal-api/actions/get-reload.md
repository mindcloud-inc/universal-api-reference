# Qlik: Get Reload

Retrieves a reload from your Qlik tenant.

```
POST https://connect.mindcloud.co/v2/universal/apps/qlik/actions/get-reload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qlik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qlik/actions/get-reload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reloadId": "67f6bd0f5a21e930bf7aee03"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qlik/actions/get-reload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reloadId": "67f6bd0f5a21e930bf7aee03"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reloadId` | string | yes | Qlik reload ID. Example: `67f6bd0f5a21e930bf7aee03`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "endTime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "status": "string",
      "tenantId": "string",
      "type": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | string |  |
| `endTime` | date |  |
| `id` | string |  |
| `status` | string |  |
| `tenantId` | string |  |
| `type` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Qlik API, this operation is `GET /api/v1/reloads/:reloadId` (base URL `https://{{credentials.tenantHost}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-reload.md) for the provider-specific parameters and requirements.

