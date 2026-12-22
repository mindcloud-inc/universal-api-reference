# Mailchimp: List Audience Segments

Retrieves segments from a Mailchimp audience.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/list-audience-segments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mailchimp `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/list-audience-segments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "list_id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/list-audience-segments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "list_id": "string"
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
| `before_created_at` | string | no |  |
| `before_updated_at` | string | no |  |
| `exclude_fields` | string | no |  |
| `fields` | string | no |  |
| `include_cleaned` | boolean | no |  |
| `include_transactional` | boolean | no |  |
| `include_unsubscribed` | boolean | no |  |
| `list_id` | string | yes | The unique ID for the Mailchimp audience. |
| `since_created_at` | string | no |  |
| `since_updated_at` | string | no |  |
| `type` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "links": [
        [
          {}
        ]
      ],
      "listId": "string",
      "segments": [
        [
          "string"
        ]
      ],
      "totalItems": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `links[]` | array<object> |  |
| `links[].href` | string |  |
| `links[].method` | string |  |
| `links[].rel` | string |  |
| `links[].schema` | string |  |
| `links[].targetSchema` | string |  |
| `listId` | string |  |
| `segments[]` | array<string> |  |
| `totalItems` | number |  |

## Native endpoint

Through the native Mailchimp API, this operation is `GET lists/:list_id/segments` (base URL `https://{{credentials.serverPrefix}}.api.mailchimp.com/3.0/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-audience-segments.md) for the provider-specific parameters and requirements.

