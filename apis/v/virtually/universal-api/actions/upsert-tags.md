# Virtually: Upsert Tags

Creates or updates tags in Virtually.

```
POST https://connect.mindcloud.co/v2/universal/apps/virtually/actions/upsert-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Virtually `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/virtually/actions/upsert-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tags[]": [
      {}
    ],
    "tags[].name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/virtually/actions/upsert-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tags[]": [{}],
      "tags[].name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tags[]` | array<object> | yes | Tags to create or update. |
| `tags[].name` | string | yes | The tag name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "tags": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tags[]` | array<object> | The upserted tags. |
| `tags[].id` | string | The tag ID. |
| `tags[].name` | string | The tag name. |

## Native endpoint

Through the native Virtually API, this operation is `PUT /api/v2/orgs/:orgId/tags` (base URL `https://app.tryvirtually.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-tags.md) for the provider-specific parameters and requirements.

