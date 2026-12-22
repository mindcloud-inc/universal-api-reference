# MailoPost: Search Recipients

Finds recipients in MailoPost by email address.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/search-recipients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailoPost `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/search-recipients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/search-recipients/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to search for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "query": "string",
      "recipients": [
        {
          "list_id": 1,
          "list_title": "string",
          "recipient_id": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `query` | string |  |
| `recipients[].list_id` | number |  |
| `recipients[].list_title` | string |  |
| `recipients[].recipient_id` | number |  |

## Native endpoint

Through the native MailoPost API, this operation is `GET /email/recipients/search` (base URL `https://api.mailopost.ru/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-recipients.md) for the provider-specific parameters and requirements.

