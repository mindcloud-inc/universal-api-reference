# Ziflow: List Proof Emails

Retrieves proof emails from Ziflow by proof ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-proof-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ziflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-proof-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-proof-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `id` | string | yes | The proof ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "emails": [
        {
          "content_url": "ava@example.com",
          "from": {
            "address": "ava@example.com",
            "name": "ava@example.com"
          },
          "sent_at": "2026-05-07T12:00:00.000Z",
          "subject": "ava@example.com",
          "to": {
            "address": "ava@example.com",
            "name": "ava@example.com"
          }
        }
      ],
      "has_more": true,
      "page": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `emails[].content_url` | string |  |
| `emails[].from.address` | string |  |
| `emails[].from.name` | string |  |
| `emails[].sent_at` | date |  |
| `emails[].subject` | string |  |
| `emails[].to.address` | string |  |
| `emails[].to.name` | string |  |
| `has_more` | boolean |  |
| `page` | number |  |

## Native endpoint

Through the native Ziflow API, this operation is `GET /proofs/:id/emails` (base URL `https://api.ziflow.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-proof-emails.md) for the provider-specific parameters and requirements.

