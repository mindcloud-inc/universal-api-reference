# Kintone: Get App

Retrieves an app from Kintone.

```
POST https://connect.mindcloud.co/v2/universal/apps/kintone/actions/get-app/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kintone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kintone/actions/get-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kintone/actions/get-app/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | number | yes | The Kintone app ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "code": "string",
      "createdAt": "string",
      "creator": {},
      "description": "string",
      "modifiedAt": "string",
      "modifier": {},
      "name": "Ava Chen",
      "spaceId": "string",
      "threadId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | string |  |
| `code` | string |  |
| `createdAt` | string |  |
| `creator` | object |  |
| `description` | string |  |
| `modifiedAt` | string |  |
| `modifier` | object |  |
| `name` | string |  |
| `spaceId` | string |  |
| `threadId` | string |  |

## Native endpoint

Through the native Kintone API, this operation is `GET /app.json` (base URL `{{credentials.baseUrl}}/k/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-app.md) for the provider-specific parameters and requirements.

