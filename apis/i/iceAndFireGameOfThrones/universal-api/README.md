# <img src="https://images.mindcloud.co/apps/icons/ice-and-fire-game-of-thrones_1785383232776.png" alt="Ice and Fire (Game of Thrones) logo" width="28" height="28"> Ice and Fire (Game of Thrones): Universal API

Explore Ice and Fire books, characters, and houses

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iceAndFireGameOfThrones/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://anapioficeandfire.com/
- **Vendor API docs:** https://github.com/joakimskoog/AnApiOfIceAndFire/wiki

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Book](actions/get-book.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-book/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookId": 1
  }
}'
```

## Actions (6)

### Book

| Action | Operation | Description |
| --- | --- | --- |
| [Get Book](actions/get-book.md) | read |  |
| [List Books](actions/list-books.md) | read |  |

### Character

| Action | Operation | Description |
| --- | --- | --- |
| [Get Character](actions/get-character.md) | read |  |
| [List Characters](actions/list-characters.md) | read |  |

### House

| Action | Operation | Description |
| --- | --- | --- |
| [Get House](actions/get-house.md) | read |  |
| [List Houses](actions/list-houses.md) | read |  |

