# Notion: Update Database



```
POST https://connect.mindcloud.co/v2/universal/apps/notion/actions/update-database/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notion/actions/update-database/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notion/actions/update-database/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | ID of a Notion database, a container for one or more data sources. |
| `parent` | object | no | The parent page or workspace to move the database to. |
| `title[]` | array<object> | no | The updated title of the database as a Notion rich text array. |
| `description[]` | array<object> | no | The updated description of the database as a Notion rich text array. |
| `isInline` | boolean | no | Whether the database should be displayed inline in the parent page. |
| `icon` | object | no | The updated icon for the database. |
| `cover` | object | no | The updated cover image for the database. |
| `inTrash` | boolean | no | Whether the database should be moved to or from the trash. |
| `isLocked` | boolean | no | Whether the database should be locked from editing in the Notion app UI. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Notion API returns.

## Native endpoint

Through the native Notion API, this operation is `PATCH /databases/:database_id` (base URL `https://api.notion.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-database.md) for the provider-specific parameters and requirements.

