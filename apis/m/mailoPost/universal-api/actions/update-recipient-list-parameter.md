# MailoPost: Update Recipient List Parameter

Updates an existing recipient list parameter in MailoPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/update-recipient-list-parameter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailoPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/update-recipient-list-parameter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/update-recipient-list-parameter/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | MailoPost recipient list identifier. |
| `id` | string | yes | MailoPost recipient list parameter identifier. |
| `title` | string | no | Recipient list parameter title. |
| `kind` | string | no | Recipient list parameter kind. Example: `string`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "kind": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `kind` | string |  |
| `title` | string |  |

## Native endpoint

Through the native MailoPost API, this operation is `PATCH /email/lists/:list-id/parameters/:id` (base URL `https://api.mailopost.ru/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-recipient-list-parameter.md) for the provider-specific parameters and requirements.

