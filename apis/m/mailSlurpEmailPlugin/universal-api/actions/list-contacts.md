# MailSlurp Email Plugin: List Contacts

Retrieves contacts from your MailSlurp account.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailSlurp Email Plugin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/list-contacts/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "company": "string",
          "createdAt": "string",
          "firstName": "Ava",
          "id": "string",
          "lastName": "Chen",
          "primaryEmailAddress": "ava@example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].company` | string |  |
| `[].createdAt` | string |  |
| `[].firstName` | string |  |
| `[].id` | string |  |
| `[].lastName` | string |  |
| `[].primaryEmailAddress` | string |  |

## Native endpoint

Through the native MailSlurp Email Plugin API, this operation is `GET /contacts` (base URL `https://api.mailslurp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

