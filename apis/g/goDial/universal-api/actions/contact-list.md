# GoDial: List Contacts

Retrieves contacts from a specific GoDial contact list.

```
POST https://connect.mindcloud.co/v2/universal/apps/goDial/actions/contact-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoDial `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDial/actions/contact-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDial/actions/contact-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | GoDial list ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": "2026-05-07T12:00:00.000Z",
      "dispo": "string",
      "email": "ava@example.com",
      "id": "string",
      "listId": "string",
      "name": "Ava Chen",
      "phone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | date |  |
| `dispo` | string |  |
| `email` | string |  |
| `id` | string |  |
| `listId` | string |  |
| `name` | string |  |
| `phone` | string |  |

## Native endpoint

Through the native GoDial API, this operation is `GET /externals/contact/list/[:listId]` (base URL `https://enterprise.godial.cc/meta/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/contact-list.md) for the provider-specific parameters and requirements.

