# Botsonic: List FAQs

Retrieves all FAQs from a Botsonic bot.

```
POST https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/list-faqs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Botsonic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/list-faqs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/list-faqs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `searchQuery` | string | no | Search for FAQs matching a query. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sortBy` | string | no | FAQ attribute to sort by. |
| `sortOrder` | string | no | Sort direction for FAQ results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ],
      "page": 1,
      "pages": 1,
      "size": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | FAQ records. |
| `page` | number | Current page. |
| `pages` | number | Total pages. |
| `size` | number | Page size. |
| `total` | number | Total FAQ records. |

## Native endpoint

Through the native Botsonic API, this operation is `GET /v1/business/bot-faq/all` (base URL `https://api.botsonic.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-faqs.md) for the provider-specific parameters and requirements.

