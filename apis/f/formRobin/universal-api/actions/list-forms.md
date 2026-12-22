# FormRobin: List Forms

Retrieves a list of forms from FormRobin.

```
POST https://connect.mindcloud.co/v2/universal/apps/formRobin/actions/list-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FormRobin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formRobin/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formRobin/actions/list-forms/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "emailNotificationsEnabled": true,
      "folderId": 1,
      "id": 1,
      "name": "Ava Chen",
      "redirectUrl": "https://example.com",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "webhookUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `emailNotificationsEnabled` | boolean |  |
| `folderId` | number |  |
| `id` | number |  |
| `name` | string |  |
| `redirectUrl` | string |  |
| `updatedAt` | date |  |
| `url` | string |  |
| `webhookUrl` | string |  |

## Native endpoint

Through the native FormRobin API, this operation is `GET /forms` (base URL `https://formrobin.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-forms.md) for the provider-specific parameters and requirements.

