# Monica CRM: Get Journal Entry

Retrieves a journal entry from Monica CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/get-journal-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Monica CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/get-journal-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "journalEntryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/get-journal-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "journalEntryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `journalEntryId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "contact": {
          "id": 1
        },
        "created_at": "string",
        "description": "string",
        "happened_at": "string",
        "id": 1,
        "object": "string",
        "title": "string",
        "updated_at": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.contact.id` | number |  |
| `data.created_at` | string |  |
| `data.description` | string |  |
| `data.happened_at` | string |  |
| `data.id` | number |  |
| `data.object` | string |  |
| `data.title` | string |  |
| `data.updated_at` | string |  |

## Native endpoint

Through the native Monica CRM API, this operation is `GET /journal/:journalEntryId` (base URL `https://app.monicahq.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-journal-entry.md) for the provider-specific parameters and requirements.

