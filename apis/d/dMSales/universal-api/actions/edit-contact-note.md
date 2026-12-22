# DMSales: Edit Contact Note

Updates an existing contact note in DMSales.

```
POST https://connect.mindcloud.co/v2/universal/apps/dMSales/actions/edit-contact-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DMSales `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dMSales/actions/edit-contact-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "baseKey": "string",
    "noteId": "string",
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dMSales/actions/edit-contact-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "baseKey": "string",
      "noteId": "string",
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tag` | string | no | Optional note tag. |
| `baseKey` | string | yes | Contact base key. |
| `noteId` | string | yes | Note UUID to edit. |
| `content` | string | yes | Updated note content. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native DMSales API, this operation is `POST /api/contact-card/edit-note` (base URL `https://app.dmsales.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/edit-contact-note.md) for the provider-specific parameters and requirements.

