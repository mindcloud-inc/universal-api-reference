# Appwrite: Get user target

Retrieves the user target from your Appwrite project.

```
POST https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/users-get-target/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/users-get-target/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string",
    "targetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/users-get-target/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string",
      "targetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | User ID. |
| `targetId` | string | yes | Target ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$createdAt": "string",
      "$id": "string",
      "$updatedAt": "string",
      "expired": true,
      "identifier": "string",
      "name": "Ava Chen",
      "providerId": "string",
      "providerType": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$createdAt` | string | Target creation time in ISO 8601 format. |
| `$id` | string | Target ID. |
| `$updatedAt` | string | Target update date in ISO 8601 format. |
| `expired` | boolean | Is the target expired. |
| `identifier` | string | The target identifier. |
| `name` | string | Target Name. |
| `providerId` | string | Provider ID. |
| `providerType` | string | The target provider type. Can be one of the following: `email`, `sms` or `push`. |
| `userId` | string | User ID. |

## Native endpoint

Through the native Appwrite API, this operation is `GET /users/{userId}/targets/{targetId}` (base URL `https://cloud.appwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/users-get-target.md) for the provider-specific parameters and requirements.

