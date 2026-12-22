# Notion: Retrieve Database (Compatibility)

Retrieves a database from Notion's compatibility endpoint.

```
POST https://connect.mindcloud.co/v2/universal/apps/notion/actions/retrieve-database-compatibility/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notion/actions/retrieve-database-compatibility/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notion/actions/retrieve-database-compatibility/run', {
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
| `databaseId` | string | yes | ID of the database. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "lastEditedTime": "2026-05-07T12:00:00.000Z",
      "object": "string",
      "title": [
        {}
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Database identifier. |
| `lastEditedTime` | date | Last edit timestamp. |
| `object` | string | Returned object type. |
| `title` | array<object> | Database title rich text array. |
| `url` | string | Database URL. |

## Native endpoint

Through the native Notion API, this operation is `GET /databases/:database_id` (base URL `https://api.notion.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-database-compatibility.md) for the provider-specific parameters and requirements.

