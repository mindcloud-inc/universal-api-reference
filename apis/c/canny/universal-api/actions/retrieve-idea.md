# Canny: Retrieve Idea

Retrieves a single idea from Canny.

```
POST https://connect.mindcloud.co/v2/universal/apps/canny/actions/retrieve-idea/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Canny `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/canny/actions/retrieve-idea/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/canny/actions/retrieve-idea/run', {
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
| `id` | string | no | The idea unique identifier. |
| `urlName` | string | no | The idea unique URL name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": {},
      "childCount": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "group": {},
      "id": "string",
      "owner": {},
      "parent": {},
      "source": {},
      "status": {},
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "urlName": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | object |  |
| `childCount` | number |  |
| `created` | date |  |
| `description` | string |  |
| `group` | object |  |
| `id` | string |  |
| `owner` | object |  |
| `parent` | object |  |
| `source` | object |  |
| `status` | object |  |
| `title` | string |  |
| `updatedAt` | date |  |
| `urlName` | string |  |

## Native endpoint

Through the native Canny API, this operation is `POST /v1/ideas/retrieve` (base URL `https://canny.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-idea.md) for the provider-specific parameters and requirements.

