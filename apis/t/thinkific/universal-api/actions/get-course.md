# Thinkific: Get Course

Retrieves a course record from Thinkific.

```
POST https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/get-course/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Thinkific `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/get-course/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/get-course/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Course identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "administratorUserIds": [
        1
      ],
      "chapterIds": [
        1
      ],
      "description": "string",
      "id": 1,
      "instructorId": 1,
      "name": "Ava Chen",
      "productId": 1,
      "reviewsEnabled": true,
      "slug": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `administratorUserIds` | array<number> |  |
| `chapterIds` | array<number> |  |
| `description` | string |  |
| `id` | number |  |
| `instructorId` | number |  |
| `name` | string |  |
| `productId` | number |  |
| `reviewsEnabled` | boolean |  |
| `slug` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native Thinkific API, this operation is `GET /courses/:id` (base URL `https://api.thinkific.com/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-course.md) for the provider-specific parameters and requirements.

