# More Good Reviews: Create Review Request

Creates a review request in More Good Reviews.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreGoodReviews/actions/create-review-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a More Good Reviews `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreGoodReviews/actions/create-review-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreGoodReviews/actions/create-review-request/run', {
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
| `email` | string | no | The customer's email address. |
| `phone` | string | no | The customer's phone number. |
| `channels[]` | array<string> | no | Include email, sms, or both channels. |
| `remindersCount` | number | no | 0 - 3 reminders. |
| `askedAt` | date | no | The date to schedule the request. If null, it will send immediately. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "phone": "string",
      "scheduled_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `phone` | string |  |
| `scheduled_at` | date |  |

## Native endpoint

Through the native More Good Reviews API, this operation is `POST /beacon/asks` (base URL `https://api.moregoodreviews.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-review-request.md) for the provider-specific parameters and requirements.

