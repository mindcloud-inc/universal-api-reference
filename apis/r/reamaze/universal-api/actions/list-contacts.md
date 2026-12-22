# Reamaze: List Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reamaze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-contacts/run', {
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
| `q` | string | no | `q` with any string will search over contacts by name or email |
| `dataKeyValue` | string | no | `data` with a hash of key/value pairs (e.g. `data[key]=value`) will return contacts with `data` matching those key/value pairs. |
| `sort` | string | no | `sort` with value set to `date` will return results in descending order of create time. The default sort when this parameter is not provided is by name. |
| `date` | date | no | `sort` with value set to `date` will return results in descending order of create time. The default sort when this parameter is not provided is by name. |
| `type` | string | no | `type` with values set to `email` or `mobile` will return only contacts that have an email address or phone number, respectively. |
| `email` | string | no | `type` with values set to `email` or `mobile` will return only contacts that have an email address or phone number, respectively. |
| `mobile` | string | no | `type` with values set to `email` or `mobile` will return only contacts that have an email address or phone number, respectively. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contacts": [
        {}
      ],
      "email": "ava@example.com",
      "friendlyName": "Ava Chen",
      "name": "Ava Chen",
      "notes": [
        {}
      ],
      "pageCount": 1,
      "pageSize": 1,
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contacts` | array<object> |  |
| `email` | string |  |
| `friendlyName` | string |  |
| `name` | string |  |
| `notes` | array<object> |  |
| `pageCount` | number |  |
| `pageSize` | number |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Reamaze API, this operation is `GET /contacts` (base URL `https://{{credentials.brand}}.reamaze.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

