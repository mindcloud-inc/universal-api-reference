# SendMails: Get Subscribers

Retrieves a list of subscribers from SendMails.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendMails/actions/get-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendMails `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendMails/actions/get-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listUid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendMails/actions/get-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listUid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listUid` | string | yes | List UID from SendMails. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "id": 1,
      "ipAddress": "string",
      "listUid": "string",
      "source": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Subscriber email address. |
| `id` | number | Subscriber numeric ID. |
| `ipAddress` | string | Subscriber IP address. |
| `listUid` | string | Owning list UID. |
| `source` | string | Subscriber source. |
| `status` | string | Subscription status. |

## Native endpoint

Through the native SendMails API, this operation is `GET /subscribers` (base URL `https://app.sendmails.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscribers.md) for the provider-specific parameters and requirements.

