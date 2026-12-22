# Maildrip: Remove contacts from a group or delete them entirely (asynchronous).



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/remove-contacts-from-a-group-or-delete-them-entirely-asynchronous/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/remove-contacts-from-a-group-or-delete-them-entirely-asynchronous/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/remove-contacts-from-a-group-or-delete-them-entirely-asynchronous/run', {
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
| `groupId` | string | no | ID of the group from which contacts will be removed. Optional if contacts array is provided. Required if resetGroup is true. |
| `contacts[]` | array<string> | no | Array of contact IDs to remove or delete. Optional if groupId with resetGroup true is provided. Required otherwise. Accepts multiple values as an array. |
| `resetGroup` | boolean | no | If true, removes all contacts from the group (requires groupId). If false, removes only specified contacts from the group. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native Maildrip API, this operation is `PUT /api/v1/contacts/delete` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-contacts-from-a-group-or-delete-them-entirely-asynchronous.md) for the provider-specific parameters and requirements.

