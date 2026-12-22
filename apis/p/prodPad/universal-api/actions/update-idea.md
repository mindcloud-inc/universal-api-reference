# ProdPad: Update Idea

Updates an existing idea in ProdPad.

```
POST https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/update-idea/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProdPad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/update-idea/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/update-idea/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes |  |
| `title` | string | no |  |
| `description` | string | no |  |
| `state` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": {
        "id": 1,
        "name": "Ava Chen",
        "slug": "string"
      },
      "actual_outcomes": "string",
      "confidence": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "creator": {
        "display_name": "Ava Chen",
        "id": 1,
        "username": "Ava Chen"
      },
      "description": "string",
      "engagement": 1,
      "id": 1,
      "impact": 1,
      "popularity": 1,
      "project_id": 1,
      "source": "string",
      "state": "string",
      "target_outcomes": "string",
      "title": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "uuid": "string",
      "web_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account.id` | number |  |
| `account.name` | string |  |
| `account.slug` | string |  |
| `actual_outcomes` | string |  |
| `confidence` | string |  |
| `created_at` | date |  |
| `creator.display_name` | string |  |
| `creator.id` | number |  |
| `creator.username` | string |  |
| `description` | string |  |
| `engagement` | number |  |
| `id` | number |  |
| `impact` | number |  |
| `popularity` | number |  |
| `project_id` | number |  |
| `source` | string |  |
| `state` | string |  |
| `target_outcomes` | string |  |
| `title` | string |  |
| `updated_at` | date |  |
| `uuid` | string |  |
| `web_url` | string |  |

## Native endpoint

Through the native ProdPad API, this operation is `PUT /ideas/:id` (base URL `https://api.prodpad.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-idea.md) for the provider-specific parameters and requirements.

