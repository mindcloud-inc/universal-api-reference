# UseINBOX: Import Contacts To List

Imports contacts into a list in UseINBOX.

```
POST https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/import-contacts-to-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UseINBOX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/import-contacts-to-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactlistId": "string",
    "contacts[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/import-contacts-to-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactlistId": "string",
      "contacts[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactlistId` | string | yes | Contact list ID that will receive the imported contacts. |
| `contacts[]` | array<object> | yes | Array of contact objects to import. Each object should follow the documented INBOX import shape with email and optional customFields. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "importedCount": 1,
      "status": "string",
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `importedCount` | number |  |
| `status` | string |  |
| `totalCount` | number |  |

## Native endpoint

Through the native UseINBOX API, this operation is `POST /inbox/v1/contactlists/:contactlistId/import` (base URL `https://useapi.useinbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/import-contacts-to-list.md) for the provider-specific parameters and requirements.

