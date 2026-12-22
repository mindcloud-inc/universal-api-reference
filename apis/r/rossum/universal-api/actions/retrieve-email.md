# Rossum: Retrieve Email

Retrieves an email from Rossum.

```
POST https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rossum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailID` | number | yes | ID of the email to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "annotations": [
        "string"
      ],
      "created_at": "2026-05-07T12:00:00.000Z",
      "documents": [
        "string"
      ],
      "id": 1,
      "inbox": "string",
      "queue": "string",
      "subject": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annotations` | array<string> | Related annotation URLs. |
| `created_at` | date | Creation timestamp. |
| `documents` | array<string> | Related document URLs. |
| `id` | number | Rossum email ID. |
| `inbox` | string | Inbox URL. |
| `queue` | string | Queue URL. |
| `subject` | string | Email subject. |
| `type` | string | Email type. |
| `url` | string | Email resource URL. |

## Native endpoint

Through the native Rossum API, this operation is `GET /emails/:emailID` (base URL `https://mindcloud.rossum.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-email.md) for the provider-specific parameters and requirements.

