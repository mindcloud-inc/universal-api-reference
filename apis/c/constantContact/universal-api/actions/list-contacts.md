# Constant Contact: List Contacts

Retrieves contact records from Constant Contact.

```
POST https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Constant Contact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/list-contacts/run', {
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
| `email` | string | no | Search contacts by a specific email address. |
| `status` | string | no | Filter contacts by lifecycle status. |
| `lists` | string | no | Filter contacts by one or more contact list IDs. |
| `segmentId` | string | no | Return contacts that match a specific segment ID. |
| `tags` | string | no | Filter contacts by one or more tag IDs. |
| `updatedAfter` | date | no | Return contacts updated after this datetime (ISO-8601). |
| `updatedBefore` | date | no | Return contacts updated before this datetime (ISO-8601). |
| `createdAfter` | date | no | Return contacts created after this datetime (ISO-8601). |
| `createdBefore` | date | no | Return contacts created before this datetime (ISO-8601). |
| `optoutAfter` | date | no | Return contacts that opted out after this datetime (ISO-8601). |
| `optoutBefore` | date | no | Return contacts that opted out before this datetime (ISO-8601). |
| `include` | string | no | Include specific contact sub-resources in the response. |
| `smsStatus` | string | no | Filter contacts by SMS consent status. |
| `includeCount` | boolean | no | Include total matching contacts count in response metadata. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contacts": [
        {}
      ],
      "contactsCount": 1,
      "links": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contacts` | array<object> | Collection of contact resources. |
| `contactsCount` | number | Total number of contacts in the response when available. |
| `links` | object | Pagination links when present. |
| `status` | string | Processing status for segment-based queries when returned. |

## Native endpoint

Through the native Constant Contact API, this operation is `GET /contacts` (base URL `https://api.cc.email/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

