# UseINBOX: Get Contact Import Status

Retrieves contact import status from UseINBOX.

```
POST https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/get-contact-import-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UseINBOX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/get-contact-import-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactListId": "string",
    "importId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/get-contact-import-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactListId": "string",
      "importId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactListId` | string | yes | Contact list ID from INBOX. |
| `importId` | string | yes | Import job ID from INBOX. |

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

Through the native UseINBOX API, this operation is `GET /inbox/v1/contactlists/:contactListId/import/:importId` (base URL `https://useapi.useinbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-import-status.md) for the provider-specific parameters and requirements.

