# HiDrive: Get App Info

Retrieves app information from HiDrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-app-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HiDrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-app-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-app-info/run', {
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
| `fields` | string | no | Comma-separated app information fields to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": 1,
      "developer": {},
      "homepage": "string",
      "id": 1,
      "name": "Ava Chen",
      "refresh_token": {
        "scope": "string"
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
| `created` | number | Application creation timestamp. |
| `developer` | object | Developer metadata for the application. |
| `homepage` | string | Application homepage URL. |
| `id` | number | HiDrive application identifier. |
| `name` | string | Application name. |
| `refresh_token` | object | Refresh-token configuration metadata. |
| `refresh_token.scope` | string | Configured refresh-token scope string. |
| `status` | string | Application status. |

## Native endpoint

Through the native HiDrive API, this operation is `GET /app/me` (base URL `https://api.hidrive.strato.com/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-app-info.md) for the provider-specific parameters and requirements.

