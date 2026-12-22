# <img src="https://images.mindcloud.co/apps/icons/image-2827-vectorized_1777380907309.png" alt="Trello logo" width="28" height="28"> Trello: Universal API

Organize work with boards, track cards, manage tasks, and collaborate.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trello/latest
- **Category:** Productivity / Project Management
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trello.com/
- **Vendor API docs:** https://developer.atlassian.com/cloud/trello/rest/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Member](actions/get-member.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trello/actions/get-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Add CheckItem to Checklist](actions/add-check-item-to-checklist.md) | create | Creates a check item in a Trello checklist. |
| [Archive Board](actions/archive-board.md) | update | Archives an existing board in Trello. |
| [Archive List](actions/archive-list.md) | update | Archives an existing list in Trello. |
| [Create Board](actions/create-board.md) | create | Creates a new board in Trello. |
| [Create Checklist](actions/create-checklist.md) | create | Creates a new checklist in Trello. |
| [Create List on Board](actions/create-list-on-board.md) | create | Creates a new list on a Trello board. |
| [Delete CheckItem from Checklist](actions/delete-check-item-from-checklist.md) | delete | Deletes a check item from a Trello checklist. |
| [Get Actions on a Card](actions/get-actions-on-a-card.md) | read | Retrieves actions on a card from Trello. |
| [Get Attachments on a Card](actions/get-attachments-on-a-card.md) | read | Retrieves attachments on a card from Trello. |
| [Get Board](actions/get-board.md) | read | Retrieves a board from Trello. |
| [Get Cards in a List](actions/get-cards-in-a-list.md) | read | Retrieves cards in a list from Trello. |
| [Get Checklists on a Card](actions/get-checklists-on-a-card.md) | read | Retrieves checklists on a card from Trello. |
| [Get List](actions/get-list.md) | read | Retrieves a list from Trello. |
| [Get Lists on a Board](actions/get-lists-on-a-board.md) | read | Retrieves lists on a board from Trello. |
| [List Boards By Member](actions/list-boards-by-member.md) | read | Retrieves boards for a member from Trello. |
| [Search Trello](actions/search-trello.md) | read | Finds boards, cards, or members in Trello. |
| [Update Board](actions/update-board.md) | update | Updates an existing board in Trello. |
| [Update List](actions/update-list.md) | update | Updates an existing list in Trello. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Add Attachment to Card](actions/add-attachment-to-card.md) | update | Adds an attachment to a Trello card. |
| [Add Comment to Card](actions/add-comment-to-card.md) | create | Creates a comment on a Trello card. |
| [Add Label to Card](actions/add-label-to-card.md) | update | Adds a label to a Trello card. |
| [Add Member to Card](actions/add-member-to-card.md) | update | Adds a member to a Trello card. |
| [Create Card](actions/create-card.md) | create | Creates a new card in Trello. |
| [Create Checklist on a Card](actions/create-checklist-on-a-card.md) | create | Creates a checklist on a Trello card. |
| [Delete Attachment from Card](actions/delete-attachment-from-card.md) | delete | Deletes an attachment from a Trello card. |
| [Delete Card](actions/delete-card.md) | delete | Deletes an existing card from Trello. |
| [Get Card](actions/get-card.md) | read | Retrieves a card from Trello. |
| [Get Cards on a Board](actions/get-cards-on-a-board.md) | read | Retrieves cards on a board from Trello. |
| [Remove Label from Card](actions/remove-label-from-card.md) | delete | Removes a label from a Trello card. |
| [Remove Member from Card](actions/remove-member-from-card.md) | delete | Removes a member from a Trello card. |
| [Update Card](actions/update-card.md) | update | Updates an existing card in Trello. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member](actions/get-member.md) | read | Retrieves a member from Trello. |

