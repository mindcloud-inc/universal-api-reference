# Discourse: List Public Users

Retrieves public forum users from Discourse.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/list-public-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/list-public-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "order": "string",
    "period": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/list-public-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "order": "string",
      "period": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `asc` | string | no | Set to true to sort ascending when supported. |
| `order` | string | yes | Directory sort field such as likes_received or post_count. |
| `page` | string | no | Directory page number. |
| `period` | string | yes | Directory period such as daily, weekly, monthly, quarterly, yearly, or all. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "directory_items": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `directory_items` | array<object> |  |
| `meta` | object |  |

## Native endpoint

Through the native Discourse API, this operation is `GET /directory_items.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-public-users.md) for the provider-specific parameters and requirements.

