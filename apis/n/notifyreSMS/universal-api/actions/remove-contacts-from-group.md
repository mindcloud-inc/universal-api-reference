# Notifyre SMS: Remove Contacts From Group

Removes contacts from a Notifyre group.

```
POST https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/remove-contacts-from-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notifyre SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/remove-contacts-from-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contacts": "string",
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/remove-contacts-from-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contacts": "string",
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contacts` | list<string> | yes | Contacts to remove from the group. |
| `groupId` | string | yes | Group identifier for removal. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "removed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `removed` | boolean | Whether the contacts were removed from the group. |

## Native endpoint

Through the native Notifyre SMS API, this operation is `DELETE /addressbook/groups/contacts` (base URL `https://api.notifyre.com/20220711`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-contacts-from-group.md) for the provider-specific parameters and requirements.

