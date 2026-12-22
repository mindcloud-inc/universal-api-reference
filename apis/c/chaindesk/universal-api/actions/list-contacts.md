# Chaindesk: List Contacts

Retrieves contacts from your Chaindesk workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/chaindesk/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chaindesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chaindesk/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chaindesk/actions/list-contacts/run', {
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
      "contacts": {
        "agentId": "string",
        "createdAt": "string",
        "email": "ava@example.com",
        "externalId": "string",
        "firstName": "Ava",
        "id": "string",
        "lastName": "Chen",
        "metadata": "string",
        "organizationId": "string",
        "phoneNumber": "string",
        "updatedAt": "string"
      },
      "count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contacts` | array<object> |  |
| `contacts.agentId` | string |  |
| `contacts.createdAt` | string |  |
| `contacts.email` | string |  |
| `contacts.externalId` | string |  |
| `contacts.firstName` | string |  |
| `contacts.id` | string |  |
| `contacts.lastName` | string |  |
| `contacts.metadata` | string |  |
| `contacts.organizationId` | string |  |
| `contacts.phoneNumber` | string |  |
| `contacts.updatedAt` | string |  |
| `count` | number |  |

## Native endpoint

Through the native Chaindesk API, this operation is `GET /contacts` (base URL `https://app.chaindesk.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

