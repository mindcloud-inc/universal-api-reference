# Brevo: List Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/brevo/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brevo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brevo/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brevo/actions/list-contacts/run', {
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
| `limit` | number | no | Maximum records to return. |
| `offset` | number | no | Number of records to skip. |
| `sort` | string | no | Sort direction (asc or desc). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contacts": [
        {
          "createdAt": "string",
          "email": "ava@example.com",
          "emailBlacklisted": true,
          "id": 1,
          "listUnsubscribed": {},
          "modifiedAt": "string",
          "smsBlacklisted": true
        }
      ],
      "count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contacts[].createdAt` | string |  |
| `contacts[].email` | string |  |
| `contacts[].emailBlacklisted` | boolean |  |
| `contacts[].id` | number |  |
| `contacts[].listUnsubscribed` | object |  |
| `contacts[].modifiedAt` | string |  |
| `contacts[].smsBlacklisted` | boolean |  |
| `count` | number |  |

## Native endpoint

Through the native Brevo API, this operation is `GET /v3/contacts` (base URL `https://api.brevo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

