# Instatus: Delete Maintenance



```
POST https://connect.mindcloud.co/v2/universal/apps/instatus/actions/delete-maintenance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instatus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instatus/actions/delete-maintenance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageId": "string",
    "maintenanceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instatus/actions/delete-maintenance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pageId": "string",
      "maintenanceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageId` | string | yes | Instatus status page ID. |
| `maintenanceId` | string | yes | Instatus maintenance ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoEnd": true,
      "autoStart": true,
      "components": [
        {}
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "duration": 1,
      "end": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "impact": "string",
      "message": "string",
      "messageHtml": "string",
      "name": "Ava Chen",
      "notify": true,
      "notifyEarly": true,
      "notifyEnd": true,
      "notifyStart": true,
      "siteId": "string",
      "start": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "translations": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updates": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoEnd` | boolean |  |
| `autoStart` | boolean |  |
| `components` | array<object> |  |
| `createdAt` | date |  |
| `duration` | number |  |
| `end` | date |  |
| `id` | string |  |
| `impact` | string |  |
| `message` | string |  |
| `messageHtml` | string |  |
| `name` | string |  |
| `notify` | boolean |  |
| `notifyEarly` | boolean |  |
| `notifyEnd` | boolean |  |
| `notifyStart` | boolean |  |
| `siteId` | string |  |
| `start` | date |  |
| `status` | string |  |
| `translations` | object |  |
| `updatedAt` | date |  |
| `updates` | array<object> |  |

## Native endpoint

Through the native Instatus API, this operation is `DELETE /v1/:page_id/maintenances/:maintenance_id` (base URL `https://api.instatus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-maintenance.md) for the provider-specific parameters and requirements.

