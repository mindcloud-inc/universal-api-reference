# Salesmate: Search Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/salesmate/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesmate/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesmate/actions/search-contacts/run', {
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
| `filterQuery` | object | no | Salesmate search filter object. Default: `{"group":{"rules":[{"data":"Jan 01, 1970 05:30 AM","field":{"type":"DateTime","fieldName":"contact.createdAt","displayName":"Created At"},"condition":"IS_AFTER","eventType":"DateTime","moduleName":"Contact"}],"operator":"AND"}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen",
      "owner": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Primary email address. |
| `id` | number | Contact ID. |
| `name` | string | Contact display name. |
| `owner` | number | Owner user ID. |

## Native endpoint

Through the native Salesmate API, this operation is `POST /contact/v4/search` (base URL `https://apis.salesmate.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

