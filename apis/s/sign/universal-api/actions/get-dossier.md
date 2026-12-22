# Sign: Get dossier

Retrieves a dossier from CM.com Sign by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/sign/actions/get-dossier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sign/actions/get-dossier/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sign/actions/get-dossier/run', {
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
      "completed": true,
      "files": [
        {}
      ],
      "id": "string",
      "invitees": [
        {}
      ],
      "locale": "string",
      "name": "Ava Chen",
      "owners": [
        {}
      ],
      "reminderIn": 1,
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed` | boolean |  |
| `files` | array<object> |  |
| `id` | string |  |
| `invitees` | array<object> |  |
| `locale` | string |  |
| `name` | string |  |
| `owners` | array<object> |  |
| `reminderIn` | number |  |
| `state` | string |  |

## Native endpoint

Through the native Sign API, this operation is `GET /dossiers/{dossierId}` (base URL `https://api.cm.com/sign-sandbox/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dossier.md) for the provider-specific parameters and requirements.

