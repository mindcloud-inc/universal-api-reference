# Agility CMS: List Content Items V1 (Preview)

Retrieves preview content items from Agility CMS v1.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/list-content-items-v1-preview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agility CMS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/list-content-items-v1-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "referenceName": "posts"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/list-content-items-v1-preview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "referenceName": "posts"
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
| `referenceName` | string | yes | The lowercase content list reference name, for example posts or categories. Default: `posts`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "contentID": 1,
          "fields": {},
          "properties": {},
          "seo": {}
        }
      ],
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> |  |
| `items[].contentID` | number |  |
| `items[].fields` | object |  |
| `items[].properties` | object |  |
| `items[].seo` | object |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Agility CMS API, this operation is `GET /v1/:guid/preview/:locale/list/:referenceName` (base URL `https://api.aglty.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-content-items-v1-preview.md) for the provider-specific parameters and requirements.

