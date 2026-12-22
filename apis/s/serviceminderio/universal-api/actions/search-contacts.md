# serviceminder.io: Search Contacts

Finds contacts in ServiceMinder by name, email, phone, or address.

```
POST https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a serviceminder.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/search-contacts/run', {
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
| `addressSearch` | string | no | Search contacts by address. |
| `emailSearch` | string | no | Search contacts by email. |
| `nameSearch` | string | no | Search contacts by name. |
| `phoneSearch` | string | no | Search contacts by phone. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idSearch` | number | no | Search contacts by identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addressSearch": "string",
      "digitalTrackingIdSearch": "string",
      "distributeLead": true,
      "emailSearch": "ava@example.com",
      "idSearch": 1,
      "limit": 1,
      "matches": [
        {}
      ],
      "message": "string",
      "nameSearch": "Ava Chen",
      "phoneSearch": "string",
      "resultCode": 1,
      "returnPmtOnFile": true,
      "skip": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addressSearch` | string |  |
| `digitalTrackingIdSearch` | string |  |
| `distributeLead` | boolean |  |
| `emailSearch` | string |  |
| `idSearch` | number |  |
| `limit` | number |  |
| `matches` | array<object> |  |
| `message` | string |  |
| `nameSearch` | string |  |
| `phoneSearch` | string |  |
| `resultCode` | number |  |
| `returnPmtOnFile` | boolean |  |
| `skip` | number |  |

## Native endpoint

Through the native serviceminder.io API, this operation is `POST /contacts/locate` (base URL `https://serviceminder.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

