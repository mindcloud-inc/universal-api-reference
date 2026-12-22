# Maildrip: Get landing pages



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-landing-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-landing-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-landing-pages/run', {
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
| `search` | string | no | Search term to filter landing pages by title |
| `limit` | string | no | Number of items per page or "all" to retrieve all pages |
| `page` | number | no | Page number for pagination |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "optInPages": [
        {}
      ],
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Number of items |
| `optInPages` | array<object> | Array of opt-in pages |
| `totalPages` | number | Total number of pages |

## Native endpoint

Through the native Maildrip API, this operation is `GET /api/v1/get-all-pages` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-landing-pages.md) for the provider-specific parameters and requirements.

