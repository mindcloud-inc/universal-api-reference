# Specific: List Conversations By Source IDs

Retrieves conversations from Specific by source IDs.

```
POST https://connect.mindcloud.co/v2/universal/apps/specific/actions/list-conversations-by-source-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Specific `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/specific/actions/list-conversations-by-source-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.sources[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/specific/actions/list-conversations-by-source-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.sources[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.sources[]` | array<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {
        "id": "string",
        "name": "Ava Chen"
      },
      "contact": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      },
      "id": "string",
      "insertedAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "plainText": "string",
      "source": {
        "id": "string",
        "name": "Ava Chen"
      },
      "sourceUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company.id` | string |  |
| `company.name` | string |  |
| `contact.email` | string |  |
| `contact.id` | string |  |
| `contact.name` | string |  |
| `id` | string |  |
| `insertedAt` | date |  |
| `name` | string |  |
| `plainText` | string |  |
| `source.id` | string |  |
| `source.name` | string |  |
| `sourceUrl` | string |  |

## Native endpoint

Through the native Specific API, this operation is `POST` (base URL `https://public-api.specific.app/graphql`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversations-by-source-ids.md) for the provider-specific parameters and requirements.

