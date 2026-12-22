# UserBit: Create Or Update Note

Creates or updates a note in UserBit.

```
POST https://connect.mindcloud.co/v2/universal/apps/userBit/actions/create-or-update-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UserBit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userBit/actions/create-or-update-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userBit/actions/create-or-update-note/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "htmlContent": "string",
      "id": "string",
      "sourceType": "string",
      "textContent": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `htmlContent` | string | HTML note content. |
| `id` | string | Note identifier. |
| `sourceType` | string | UserBit note source type. |
| `textContent` | string | Plain-text note content. |
| `title` | string | Note title. |

## Native endpoint

Through the native UserBit API, this operation is `POST /v1/notes/create-update` (base URL `https://userbit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-update-note.md) for the provider-specific parameters and requirements.

