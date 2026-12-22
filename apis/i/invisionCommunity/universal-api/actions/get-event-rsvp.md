# Invision Community: Get Event RSVP



```
POST https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-event-rsvp/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invision Community `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-event-rsvp/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "member_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-event-rsvp/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "member_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Event identifier. |
| `member_id` | number | yes | Member identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "memberId": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `memberId` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Invision Community API, this operation is `GET /calendar/events/:id/rsvps/:member_id` (base URL `{{credentials.communityBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-rsvp.md) for the provider-specific parameters and requirements.

