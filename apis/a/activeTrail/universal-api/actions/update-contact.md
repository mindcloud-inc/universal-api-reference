# ActiveTrail: Update Contact

Updates an existing contact in ActiveTrail.

```
POST https://connect.mindcloud.co/v2/universal/apps/activeTrail/actions/update-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActiveTrail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activeTrail/actions/update-contact/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activeTrail/actions/update-contact/run', {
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
| `anniversary` | date | no | Contact field. |
| `birthday` | date | no | Contact field. |
| `doubleOptin` | string | no | Double opt-in settings. |
| `email` | string | no | Required if SMS is null. |
| `firstName` | string | no | Contact field. |
| `id` | number | yes | Contact id. Can be found using the contacts list endpoint. |
| `lastName` | string | no | Contact field. |
| `sms` | string | no | Required if email is null. |
| `smsStatus` | string | no | Choose the SMS status. |
| `status` | string | no | Choose the contact status. |
| `subscribeIp` | string | no | The subscribe IP. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ActiveTrail API returns.

## Native endpoint

Through the native ActiveTrail API, this operation is `PUT /contacts/:id` (base URL `https://webapi.mymarketing.co.il/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contact.md) for the provider-specific parameters and requirements.

