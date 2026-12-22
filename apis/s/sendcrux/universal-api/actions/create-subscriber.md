# Sendcrux: Create Subscriber

Creates a new subscriber in a Sendcrux email list.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/create-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendcrux `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/create-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "EMAIL": "ava@example.com",
    "list_uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/create-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "EMAIL": "ava@example.com",
      "list_uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `EMAIL` | string | yes | The subscriber email address. |
| `FIRST_NAME` | string | no | The subscriber first name. |
| `LAST_NAME` | string | no | The subscriber last name. |
| `list_uid` | string | yes | The unique identifier of the list that should receive the subscriber. |
| `tag` | string | no | A comma-separated list of tags to assign to the subscriber. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "status": 1,
      "subscriber_uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `status` | number |  |
| `subscriber_uid` | string |  |

## Native endpoint

Through the native Sendcrux API, this operation is `POST /api/v1/subscribers` (base URL `https://sendcrux.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-subscriber.md) for the provider-specific parameters and requirements.

