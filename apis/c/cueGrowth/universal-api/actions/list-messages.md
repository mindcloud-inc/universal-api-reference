# CueGrowth: List Messages



```
POST https://connect.mindcloud.co/v2/universal/apps/cueGrowth/actions/list-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CueGrowth `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cueGrowth/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cueGrowth/actions/list-messages/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number for pagination. |
| `pageSize` | number | no | Page size for pagination. Maximum 100. |
| `sentDateGt` | date | no | Filter messages sent after this ISO 8601 datetime. |
| `sentDateLt` | date | no | Filter messages sent before this ISO 8601 datetime. |
| `campaigns` | number | no | Filter messages sent or received by campaign ID. |
| `users` | number | no | Filter messages sent or received by user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "next": "string",
      "previous": "string",
      "results": [
        {
          "campaign": {
            "id": 1,
            "name": "Ava Chen",
            "type": "string"
          },
          "content": "string",
          "id": 1,
          "receiver": {
            "email": "ava@example.com",
            "first_name": "Ava",
            "id": 1,
            "last_name": "Chen",
            "linkedin_url": "https://example.com",
            "username": "Ava Chen"
          },
          "sent_date": "string",
          "type": "string",
          "user": {
            "email": "ava@example.com",
            "id": 1
          }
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
| `count` | number |  |
| `next` | string |  |
| `previous` | string |  |
| `results[].campaign.id` | number |  |
| `results[].campaign.name` | string |  |
| `results[].campaign.type` | string |  |
| `results[].content` | string |  |
| `results[].id` | number |  |
| `results[].receiver.email` | string |  |
| `results[].receiver.first_name` | string |  |
| `results[].receiver.id` | number |  |
| `results[].receiver.last_name` | string |  |
| `results[].receiver.linkedin_url` | string |  |
| `results[].receiver.username` | string |  |
| `results[].sent_date` | string |  |
| `results[].type` | string |  |
| `results[].user.email` | string |  |
| `results[].user.id` | number |  |

## Native endpoint

Through the native CueGrowth API, this operation is `GET /messages` (base URL `https://api.cuegrowth.ai/public/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-messages.md) for the provider-specific parameters and requirements.

