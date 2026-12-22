# Systeme.io: Remove Contact Tag

Removes a tag from a contact in Systeme.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/systemeio/actions/remove-contact-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Systeme.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/systemeio/actions/remove-contact-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "tagId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/systemeio/actions/remove-contact-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "tagId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Contact identifier. |
| `tagId` | string | yes | Tag identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "tagId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `tagId` | string |  |

## Native endpoint

Through the native Systeme.io API, this operation is `DELETE /api/contacts/:id/tags/:tagId` (base URL `https://api.systeme.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-contact-tag.md) for the provider-specific parameters and requirements.

