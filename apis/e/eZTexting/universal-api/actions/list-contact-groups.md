# EZ Texting: List Contact Groups

Retrieves contact groups from EZ Texting.

```
POST https://connect.mindcloud.co/v2/universal/apps/eZTexting/actions/list-contact-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EZ Texting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eZTexting/actions/list-contact-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eZTexting/actions/list-contact-groups/run', {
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
| `filters[name][like]` | string | no | Filter contact groups by name |
| `page` | number | no | Page offset starting at 0 |
| `size` | number | no | Page size |
| `sort` | string | no | Sort field and direction |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactsCount": 1,
      "id": "string",
      "name": "Ava Chen",
      "note": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactsCount` | number |  |
| `id` | string |  |
| `name` | string |  |
| `note` | string |  |

## Native endpoint

Through the native EZ Texting API, this operation is `GET /contact-groups` (base URL `https://a.eztexting.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-groups.md) for the provider-specific parameters and requirements.

