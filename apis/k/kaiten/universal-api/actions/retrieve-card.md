# Kaiten: Retrieve Card

Retrieves a card from Kaiten.

```
POST https://connect.mindcloud.co/v2/universal/apps/kaiten/actions/retrieve-card/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kaiten `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kaiten/actions/retrieve-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cardId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kaiten/actions/retrieve-card/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cardId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cardId` | number | yes | The Kaiten card ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "asap": true,
      "board_id": 1,
      "board": {
        "id": 1,
        "title": "string"
      },
      "column_id": 1,
      "column": {
        "id": 1,
        "title": "string"
      },
      "comments_total": 1,
      "condition": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "due_date": "2026-05-07T12:00:00.000Z",
      "external_links": [
        {
          "url": "https://example.com"
        }
      ],
      "files": [
        {
          "url": "https://example.com"
        }
      ],
      "id": 1,
      "lane_id": 1,
      "lane": {
        "id": 1,
        "title": "string"
      },
      "members": [
        {
          "id": 1
        }
      ],
      "owner_id": 1,
      "owner": {
        "full_name": "Ava Chen",
        "id": 1
      },
      "path_data": {
        "board": {
          "id": 1,
          "title": "string"
        },
        "space": {
          "id": 1,
          "title": "string"
        }
      },
      "sort_order": 1,
      "source": "string",
      "state": 1,
      "tags": [
        {
          "id": 1
        }
      ],
      "title": "string",
      "type_id": 1,
      "type": {
        "id": 1,
        "name": "Ava Chen"
      },
      "uid": "string",
      "updated": "2026-05-07T12:00:00.000Z",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `asap` | boolean |  |
| `board_id` | number |  |
| `board.id` | number |  |
| `board.title` | string |  |
| `column_id` | number |  |
| `column.id` | number |  |
| `column.title` | string |  |
| `comments_total` | number |  |
| `condition` | number |  |
| `created` | date |  |
| `description` | string |  |
| `due_date` | date |  |
| `external_links[].url` | string |  |
| `files[].url` | string |  |
| `id` | number |  |
| `lane_id` | number |  |
| `lane.id` | number |  |
| `lane.title` | string |  |
| `members[].id` | number |  |
| `owner_id` | number |  |
| `owner.full_name` | string |  |
| `owner.id` | number |  |
| `path_data.board.id` | number |  |
| `path_data.board.title` | string |  |
| `path_data.space.id` | number |  |
| `path_data.space.title` | string |  |
| `sort_order` | number |  |
| `source` | string |  |
| `state` | number |  |
| `tags[].id` | number |  |
| `title` | string |  |
| `type_id` | number |  |
| `type.id` | number |  |
| `type.name` | string |  |
| `uid` | string |  |
| `updated` | date |  |
| `version` | number |  |

## Native endpoint

Through the native Kaiten API, this operation is `GET /cards/:cardId` (base URL `https://{{credentials.companyDomain}}.kaiten.ru/api/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-card.md) for the provider-specific parameters and requirements.

