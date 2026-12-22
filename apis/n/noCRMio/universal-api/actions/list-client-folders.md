# noCRM.io: List Client Folders

Retrieves client folders from noCRM.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/noCRMio/actions/list-client-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a noCRM.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/noCRMio/actions/list-client-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/noCRMio/actions/list-client-folders/run', {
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
| `direction` | string | no | Sort direction for returned client folders. Default: `asc`. |
| `order` | string | no | Sort client folders by name or id. Default: `name`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "extendedInfo": {
        "permalink": "https://example.com"
      },
      "id": 1,
      "isActive": true,
      "name": "Ava Chen",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `description` | string |  |
| `extendedInfo.permalink` | string |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `name` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native noCRM.io API, this operation is `GET /clients` (base URL `{{credentials.baseUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-client-folders.md) for the provider-specific parameters and requirements.

