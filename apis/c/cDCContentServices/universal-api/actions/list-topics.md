# CDC Content Services: List Topics

Retrieves topics from CDC Content Services.

```
POST https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-topics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CDC Content Services `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-topics/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-topics/run', {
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
| `showChild` | boolean | no | Return sub-topics in the items attribute when true. |
| `language` | string | no | Filter topics by language. CDC defaults to English when omitted. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaType` | string | no | Filter topics using a CDC media type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "displayOrdinal": 1,
      "id": 1,
      "items": [
        {}
      ],
      "language": "string",
      "mediaUsageCount": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Topic description. |
| `displayOrdinal` | number | Display order. |
| `id` | number | Topic identifier. |
| `items` | array<object> | Child topic items. |
| `language` | string | Topic language. |
| `mediaUsageCount` | number | Number of tagged media items. |
| `name` | string | Topic name. |

## Native endpoint

Through the native CDC Content Services API, this operation is `GET /v2/resources/topics` (base URL `https://tools.cdc.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-topics.md) for the provider-specific parameters and requirements.

