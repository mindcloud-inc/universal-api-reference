# Sertifier: Get Credential

Retrieves a credential from a Sertifier workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/sertifier/actions/get-credential/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sertifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sertifier/actions/get-credential/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "credential_id": "Credential ID"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sertifier/actions/get-credential/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "credential_id": "Credential ID"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `credential_id` | string | yes | Example: `Credential ID`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "badgeImageLink": {},
      "certificateImageLink": {},
      "certificateNO": "string",
      "createDate": "string",
      "email": {},
      "emailTracking": 1,
      "expireDate": {},
      "id": "string",
      "isPublic": true,
      "issueDate": "string",
      "name": "Ava Chen",
      "recipientId": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `badgeImageLink` | object |  |
| `certificateImageLink` | object |  |
| `certificateNO` | string |  |
| `createDate` | string |  |
| `email` | object |  |
| `emailTracking` | number |  |
| `expireDate` | object |  |
| `id` | string |  |
| `isPublic` | boolean |  |
| `issueDate` | string |  |
| `name` | string |  |
| `recipientId` | string |  |
| `status` | number |  |

## Native endpoint

Through the native Sertifier API, this operation is `GET /credential/:credential_id` (base URL `https://b2b.sertifier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credential.md) for the provider-specific parameters and requirements.

