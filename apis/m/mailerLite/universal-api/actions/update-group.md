# MailerLite: Update Group

Updates an existing group in MailerLite.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/update-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerLite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/update-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "group_id": "180900000000000001",
    "name": "MC Wizard Stage3 Group Updated"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/update-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "group_id": "180900000000000001",
      "name": "MC Wizard Stage3 Group Updated"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `group_id` | string | yes | Existing MailerLite group identifier. Example: `180900000000000001`. |
| `name` | string | yes | New name for the MailerLite group. Example: `MC Wizard Stage3 Group Updated`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeCount": 1,
      "bouncedCount": 1,
      "clickRate": {},
      "clicksCount": 1,
      "createdAt": "string",
      "id": "string",
      "junkCount": 1,
      "name": "Ava Chen",
      "openRate": {},
      "opensCount": 1,
      "sentCount": 1,
      "unconfirmedCount": 1,
      "unsubscribedCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeCount` | number |  |
| `bouncedCount` | number |  |
| `clickRate` | object |  |
| `clicksCount` | number |  |
| `createdAt` | string |  |
| `id` | string |  |
| `junkCount` | number |  |
| `name` | string |  |
| `openRate` | object |  |
| `opensCount` | number |  |
| `sentCount` | number |  |
| `unconfirmedCount` | number |  |
| `unsubscribedCount` | number |  |

## Native endpoint

Through the native MailerLite API, this operation is `PUT /groups/:group_id` (base URL `https://connect.mailerlite.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-group.md) for the provider-specific parameters and requirements.

