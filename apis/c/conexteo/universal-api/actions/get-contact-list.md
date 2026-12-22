# Conexteo: Get Contact List

Retrieves a contact list from Conexteo.

```
POST https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/get-contact-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conexteo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/get-contact-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/get-contact-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Identifier of the contact list to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contacts_count": 1,
      "id": 1,
      "name": "Ava Chen",
      "rcsCapabilityStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contacts_count` | number | Number of contacts in the list. |
| `id` | number | Contact-list identifier. |
| `name` | string | Contact-list name. |
| `rcsCapabilityStatus` | string | Provider RCS capability status for the list. |

## Native endpoint

Through the native Conexteo API, this operation is `GET /contactlists/:id` (base URL `https://api.conexteo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-list.md) for the provider-specific parameters and requirements.

