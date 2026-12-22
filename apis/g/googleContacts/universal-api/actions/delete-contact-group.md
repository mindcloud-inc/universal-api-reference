# Google Contacts: Delete Contact Group

Deletes an existing contact group from Google Contacts.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/delete-contact-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Contacts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/delete-contact-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/delete-contact-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resourceName` | string | yes | Contact group ID segment (for example, 4818b05f0a06bc27). |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deleteContacts` | boolean | no | If true, also delete member contacts when deleting the group. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "resourceName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `resourceName` | string |  |

## Native endpoint

Through the native Google Contacts API, this operation is `DELETE /v1/contactGroups/:resourceName` (base URL `https://people.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-contact-group.md) for the provider-specific parameters and requirements.

