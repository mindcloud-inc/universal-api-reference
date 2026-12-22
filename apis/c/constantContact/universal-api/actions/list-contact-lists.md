# Constant Contact: List Contact Lists

Retrieves contact lists from Constant Contact.

```
POST https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/list-contact-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Constant Contact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/list-contact-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/list-contact-lists/run', {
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
| `includeCount` | boolean | no | Include total number of matching contact lists. |
| `includeMembershipCount` | string | no | Include list membership totals (`active` or `all`). |
| `name` | string | no | Filter by exact contact list name. |
| `status` | string | no | Filter by list status. |
| `channelType` | string | no | Filter by channel type (`email` or `sms`). |
| `includeSmsMembershipCount` | boolean | no | Include SMS member totals when channel type is `sms`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "links": {},
      "lists": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `links` | object | Pagination links when present. |
| `lists` | array<object> | Collection of contact list resources. |

## Native endpoint

Through the native Constant Contact API, this operation is `GET /contact_lists` (base URL `https://api.cc.email/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-lists.md) for the provider-specific parameters and requirements.

