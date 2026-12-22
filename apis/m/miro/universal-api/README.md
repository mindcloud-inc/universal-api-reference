# <img src="https://images.mindcloud.co/apps/icons/miro_1772994911645.png" alt="Miro logo" width="28" height="28"> Miro: Universal API

Brainstorm ideas, run workshops, map processes, and collaborate visually.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/miro/latest
- **Category:** Productivity / Project Management
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://miro.com
- **Vendor API docs:** https://developers.miro.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Access Token Context](actions/get-access-token-context.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/miro/actions/get-access-token-context/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token Context](actions/get-access-token-context.md) | read | Retrieves access token context from Miro. |

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [Create Board](actions/create-board.md) | create | Creates a new board in Miro. |
| [Delete Board](actions/delete-board.md) | delete | Deletes an existing board from Miro. |
| [Get Board](actions/get-board.md) | read | Retrieves a board from Miro. |
| [List Boards](actions/list-boards.md) | read | Retrieves boards from Miro. |
| [Update Board](actions/update-board.md) | update | Updates an existing board in Miro. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Items](actions/list-items.md) | read | Retrieves items from a Miro board. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card](actions/create-card.md) | create | Creates a new card in Miro. |
| [Create Sticky Note](actions/create-sticky-note.md) | create | Creates a new sticky note in Miro. |
| [Create Text](actions/create-text.md) | create | Creates a new text item in Miro. |
| [Delete Card](actions/delete-card.md) | delete | Deletes an existing card from Miro. |
| [Delete Item](actions/delete-item.md) | delete | Deletes an item from a Miro board. |
| [Delete Sticky Note](actions/delete-sticky-note.md) | delete | Deletes an existing sticky note from Miro. |
| [Delete Text](actions/delete-text.md) | delete | Deletes an existing text item from Miro. |
| [Get Card](actions/get-card.md) | read | Retrieves a card from Miro. |
| [Get Item](actions/get-item.md) | read | Retrieves an item from a Miro board. |
| [Get Sticky Note](actions/get-sticky-note.md) | read | Retrieves a sticky note from Miro. |
| [Get Text](actions/get-text.md) | read | Retrieves a text item from Miro. |
| [List Board Members](actions/list-board-members.md) | read | Retrieves board members from Miro. |
| [Remove Board Member](actions/remove-board-member.md) | delete | Removes a board member from Miro. |
| [Share Board](actions/share-board.md) | create | Shares a board with a member in Miro. |
| [Update Card](actions/update-card.md) | update | Updates an existing card in Miro. |
| [Update Item Position](actions/update-item-position.md) | update | Updates an item's position or parent in Miro. |
| [Update Sticky Note](actions/update-sticky-note.md) | update | Updates an existing sticky note in Miro. |
| [Update Text](actions/update-text.md) | update | Updates an existing text item in Miro. |

