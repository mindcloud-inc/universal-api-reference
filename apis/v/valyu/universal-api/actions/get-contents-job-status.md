# Valyu: Get Contents Job Status



```
POST https://connect.mindcloud.co/v2/universal/apps/valyu/actions/get-contents-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Valyu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/valyu/actions/get-contents-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "job_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/valyu/actions/get-contents-job-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "job_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `job_id` | string | yes | The contents job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "dataType": "string",
      "description": "string",
      "id": "string",
      "imageUrl": {},
      "length": 1,
      "navLinks": [
        {}
      ],
      "orgId": "string",
      "price": 1,
      "publicationDate": "2026-05-07T12:00:00.000Z",
      "source": "string",
      "sourceType": "string",
      "status": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string |  |
| `dataType` | string |  |
| `description` | string |  |
| `id` | string |  |
| `imageUrl` | object |  |
| `length` | number |  |
| `navLinks` | array<object> |  |
| `orgId` | string |  |
| `price` | number |  |
| `publicationDate` | date |  |
| `source` | string |  |
| `sourceType` | string |  |
| `status` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Valyu API, this operation is `GET /contents/jobs/:job_id` (base URL `https://api.valyu.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contents-job-status.md) for the provider-specific parameters and requirements.

