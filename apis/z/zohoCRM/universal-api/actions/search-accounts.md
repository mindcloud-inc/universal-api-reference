# Zoho CRM: Search Accounts

Finds account records in Zoho CRM by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/search-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho CRM `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/search-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/search-accounts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `criteria` | string | no | Use Zoho criteria syntax. Provide one of Criteria, Email, Phone, or Word. Example: `(Account_Name:equals:Zylker)`. |
| `word` | string | no | Search by a free-text word. Provide one of Criteria, Email, Phone, or Word. Example: `Zylker`. |
| `email` | string | no | Search by an exact email address. Provide one of Criteria, Email, Phone, or Word. Example: `sales@zylker.com`. |
| `phone` | string | no | Search by an exact phone number. Provide one of Criteria, Email, Phone, or Word. Example: `+1 555 555 5555`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no | Comma-separated API names of fields to include in the response. Example: `Account_Name,Phone,Website`. |
| `converted` | boolean | no | Whether to include converted records in the result. |
| `approved` | boolean | no | Whether to restrict the result to approved records. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountName": "Ava Chen",
      "id": "string",
      "phone": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountName` | string |  |
| `id` | string |  |
| `phone` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Zoho CRM API, this operation is `GET /Accounts/search` (base URL `{{credentials.accessTokenRequest.api_domain}}/crm/v8`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-accounts.md) for the provider-specific parameters and requirements.

