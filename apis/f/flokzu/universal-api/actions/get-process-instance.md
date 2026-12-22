# Flokzu: Get Process Instance



```
POST https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/get-process-instance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flokzu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/get-process-instance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/get-process-instance/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "activeTasks": [
          [
            {}
          ]
        ],
        "downloadKey": "string",
        "fields": {},
        "identifier": "string",
        "initiatedBy": "string",
        "initiationDate": "2026-05-07T12:00:00.000Z",
        "lockStatus": 1,
        "summary": "string",
        "tenantName": "Ava Chen"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.activeTasks[]` | array<object> |  |
| `data.activeTasks[].assignedRoles[]` | array<string> |  |
| `data.activeTasks[].assignedUsers[]` | array<string> |  |
| `data.activeTasks[].creationDate` | date |  |
| `data.activeTasks[].name` | string |  |
| `data.downloadKey` | string |  |
| `data.fields` | object |  |
| `data.identifier` | string |  |
| `data.initiatedBy` | string |  |
| `data.initiationDate` | date |  |
| `data.lockStatus` | number |  |
| `data.summary` | string |  |
| `data.tenantName` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Flokzu API, this operation is `GET /v2/process/instance` (base URL `https://app.flokzu.com/flokzuopenapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-process-instance.md) for the provider-specific parameters and requirements.

