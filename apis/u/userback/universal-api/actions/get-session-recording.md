# Userback: Get Session Recording

Retrieves a Userback session recording by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/userback/actions/get-session-recording/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Userback `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userback/actions/get-session-recording/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "32883451"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userback/actions/get-session-recording/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "32883451"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The session recording ID to retrieve. Example: `32883451`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "string",
      "domain": "string",
      "duration": 1,
      "id": 1,
      "location": "string",
      "shareUrl": "https://example.com",
      "tag": "string",
      "userAgent": "string",
      "userIdentification": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string |  |
| `domain` | string |  |
| `duration` | number |  |
| `id` | number |  |
| `location` | string |  |
| `shareUrl` | string |  |
| `tag` | string |  |
| `userAgent` | string |  |
| `userIdentification` | string |  |

## Native endpoint

Through the native Userback API, this operation is `GET /sessionRecording/:id` (base URL `https://rest.userback.io/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-session-recording.md) for the provider-specific parameters and requirements.

