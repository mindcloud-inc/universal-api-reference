# Sendcrux: List Subscribed Subscribers

Retrieves subscribed subscribers from a Sendcrux email list.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/list-subscribed-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendcrux `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/list-subscribed-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "list_uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/list-subscribed-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `list_uid` | string | yes | The UID of the list whose subscribed subscribers you want to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "COMPANY": "string",
      "COUNTRY": "string",
      "email": "ava@example.com",
      "FIRST_NAME": "Ava",
      "LAST_NAME": "Chen",
      "mxrecords": "string",
      "mxrecords_rawvalue": "string",
      "PHONE_NUMBER": "string",
      "status": "string",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `COMPANY` | string |  |
| `COUNTRY` | string |  |
| `email` | string |  |
| `FIRST_NAME` | string |  |
| `LAST_NAME` | string |  |
| `mxrecords` | string |  |
| `mxrecords_rawvalue` | string |  |
| `PHONE_NUMBER` | string |  |
| `status` | string |  |
| `uid` | string |  |

## Native endpoint

Through the native Sendcrux API, this operation is `GET /api/v1/subscribers` (base URL `https://sendcrux.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscribed-subscribers.md) for the provider-specific parameters and requirements.

