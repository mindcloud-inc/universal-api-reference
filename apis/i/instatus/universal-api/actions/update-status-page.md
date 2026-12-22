# Instatus: Update Status Page



```
POST https://connect.mindcloud.co/v2/universal/apps/instatus/actions/update-status-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instatus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instatus/actions/update-status-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instatus/actions/update-status-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no | Status page name. |
| `pageId` | string | yes | Instatus status page ID. |
| `status` | string | no | Status page status value, such as UP or HASISSUES. |
| `subdomain` | string | no | Status page subdomain. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customDomain": "string",
      "id": "string",
      "language": "string",
      "mainStatus": "string",
      "name": "Ava Chen",
      "private": true,
      "status": "string",
      "subdomain": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "websiteUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `customDomain` | string |  |
| `id` | string |  |
| `language` | string |  |
| `mainStatus` | string |  |
| `name` | string |  |
| `private` | boolean |  |
| `status` | string |  |
| `subdomain` | string |  |
| `updatedAt` | date |  |
| `websiteUrl` | string |  |

## Native endpoint

Through the native Instatus API, this operation is `PUT /v2/:page_id` (base URL `https://api.instatus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-status-page.md) for the provider-specific parameters and requirements.

