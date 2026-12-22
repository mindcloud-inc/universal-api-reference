# Cryotos: Search Email Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/search-email-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryotos `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/search-email-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/search-email-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The email template search text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "body": "string",
      "bodyTemplate": "string",
      "creationDate": "string",
      "filterBy": "string",
      "id": 1,
      "moduleName": "Ava Chen",
      "name": "Ava Chen",
      "searchText": "string",
      "subject": "string",
      "toAddresses": [
        "string"
      ],
      "updationDate": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `body` | string |  |
| `bodyTemplate` | string |  |
| `creationDate` | string |  |
| `filterBy` | string |  |
| `id` | number |  |
| `moduleName` | string |  |
| `name` | string |  |
| `searchText` | string |  |
| `subject` | string |  |
| `toAddresses` | array<string> |  |
| `updationDate` | string |  |
| `version` | number |  |

## Native endpoint

Through the native Cryotos API, this operation is `GET /api/dropdown/emailTemplate/_autocomplete/:text` (base URL `https://app.cryotos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-email-templates.md) for the provider-specific parameters and requirements.

