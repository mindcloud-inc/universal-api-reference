# Wati: List Contacts

Retrieves contacts from Wati using optional filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/wati/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wati `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wati/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wati/actions/list-contacts/run', {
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
| `pageSize` | number | no | Number of contacts to return per page. Default: `10`. |
| `pageNumber` | number | no | Page number to return. Default: `1`. |
| `name` | string | no | Filter contacts by name. |
| `attribute` | string | no | Filter contacts by attribute. |
| `createdDate` | date | no | Filter contacts by created date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "loginUserPhone": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `loginUserPhone` | string | Connected Wati phone number returned by the tenant. |
| `result` | string | Provider status string. |

## Native endpoint

Through the native Wati API, this operation is `GET /api/v1/getContacts` (base URL `{{credentials.apiEndpointUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

