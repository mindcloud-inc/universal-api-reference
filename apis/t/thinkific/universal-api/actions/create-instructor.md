# Thinkific: Create Instructor

Creates a new instructor in Thinkific.

```
POST https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/create-instructor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Thinkific `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/create-instructor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstName": "Ava",
    "lastName": "Chen",
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/create-instructor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstName": "Ava",
      "lastName": "Chen",
      "slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | no | Instructor email address. |
| `firstName` | string | yes | Instructor first name. |
| `lastName` | string | yes | Instructor last name. |
| `slug` | string | yes | Unique instructor slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatarUrl": "https://example.com",
      "bio": "string",
      "createdAt": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "slug": "string",
      "title": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarUrl` | string |  |
| `bio` | string |  |
| `createdAt` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `slug` | string |  |
| `title` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native Thinkific API, this operation is `POST /instructors` (base URL `https://api.thinkific.com/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-instructor.md) for the provider-specific parameters and requirements.

