# Eventee: List Reviews

Retrieves reviews from Eventee.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventee/actions/list-reviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventee/actions/list-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventee/actions/list-reviews/run', {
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
      "comment": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "device": "string",
      "id": 1,
      "lecture": {},
      "lectureId": 1,
      "OS": "string",
      "stars": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": 1,
      "username": "Ava Chen",
      "userphoto": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string | Review comment text. |
| `createdAt` | date | Review creation datetime. |
| `device` | string | Client device label. |
| `id` | number | Review ID. |
| `lecture` | object | Lecture object tied to the review. |
| `lectureId` | number | Reviewed lecture ID. |
| `OS` | string | Client operating system. |
| `stars` | number | Star rating. |
| `updatedAt` | date | Review update datetime. |
| `userId` | number | Reviewer user ID. |
| `username` | string | Reviewer username. |
| `userphoto` | string | Reviewer photo URL. |

## Native endpoint

Through the native Eventee API, this operation is `GET /reviews` (base URL `https://api.eventee.com/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reviews.md) for the provider-specific parameters and requirements.

