# Wufoo: List Form Comments

Retrieves comments from a specific Wufoo form.

```
POST https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-form-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wufoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-form-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-form-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | The form hash or identifier whose comments to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commentedBy": "string",
      "commentId": 1,
      "dateCreated": "string",
      "entryId": 1,
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commentedBy` | string | Who created the comment. |
| `commentId` | number | The comment identifier. |
| `dateCreated` | string | When the comment was created. |
| `entryId` | number | The entry the comment belongs to. |
| `text` | string | The comment text. |

## Native endpoint

Through the native Wufoo API, this operation is `GET /forms/:identifier/comments.json` (base URL `https://{{credentials.subdomain}}.wufoo.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-form-comments.md) for the provider-specific parameters and requirements.

