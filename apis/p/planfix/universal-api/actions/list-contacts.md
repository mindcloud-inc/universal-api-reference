# Planfix: List Contacts

Retrieves contacts and companies from Planfix.

```
POST https://connect.mindcloud.co/v2/universal/apps/planfix/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planfix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planfix/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planfix/actions/list-contacts/run', {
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
| `fields` | string | no | Comma-delimited contact fields to return. Default: `id,name,isCompany,email`. |
| `pageSize` | number | no | Number of contacts to return. Default: `100`. |
| `offset` | number | no | Contact list offset. Default: `0`. |
| `isCompany` | boolean | no | True for companies, false for people. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterId` | string | no | Saved Planfix contact filter identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "id": 1,
      "isCompany": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `id` | number |  |
| `isCompany` | boolean |  |
| `name` | string |  |

## Native endpoint

Through the native Planfix API, this operation is `POST /contact/list` (base URL `{{credentials.accountBaseUrl}}/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

