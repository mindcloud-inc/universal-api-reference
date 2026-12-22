# <img src="https://images.mindcloud.co/apps/icons/kaiten_1774649360795.png" alt="Kaiten logo" width="28" height="28"> Kaiten: Universal API

Kaiten is a project management platform for spaces, boards, cards, comments, members, tags, and workflow collaboration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kaiten/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kaiten.ru/
- **Vendor API docs:** https://developers.kaiten.ru/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Current User](actions/retrieve-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kaiten/actions/retrieve-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Board](actions/retrieve-board.md) | read | Retrieves a board from Kaiten. |
| [Retrieve List of Boards](actions/retrieve-list-of-boards.md) | read | Retrieves boards from a Kaiten space. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment](actions/add-comment.md) | create | Creates a comment on a Kaiten card. |
| [Remove Comment](actions/remove-comment.md) | delete | Deletes an existing comment from Kaiten. |
| [Retrieve Card Comments](actions/retrieve-card-comments.md) | read | Retrieves comments for a Kaiten card. |
| [Update Comment](actions/update-comment.md) | update | Updates an existing comment in Kaiten. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Add Member to Card](actions/add-member-to-card.md) | create | Adds a member to a Kaiten card. |
| [Remove Member from Card](actions/remove-member-from-card.md) | delete | Removes a member from a Kaiten card. |
| [Retrieve List of Card Members](actions/retrieve-list-of-card-members.md) | read | Retrieves members for a Kaiten card. |
| [Update Member Role](actions/update-member-role.md) | update | Updates a card member role in Kaiten. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve List of Tags](actions/retrieve-list-of-tags.md) | read | Retrieves tags from Kaiten. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag](actions/add-tag.md) | create | Creates a tag in Kaiten. |
| [Add Tag to Card](actions/add-tag-to-card.md) | create | Adds a tag to a Kaiten card. |
| [Remove Tag from Card](actions/remove-tag-from-card.md) | delete | Removes a tag from a Kaiten card. |
| [Retrieve List of Card Tags](actions/retrieve-list-of-card-tags.md) | read | Retrieves tags for a Kaiten card. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card](actions/create-card.md) | create | Creates a card in Kaiten. |
| [Delete Card](actions/delete-card.md) | delete | Deletes an existing card from Kaiten. |
| [Retrieve Card](actions/retrieve-card.md) | read | Retrieves a card from Kaiten. |
| [Retrieve List of Cards](actions/retrieve-list-of-cards.md) | read | Retrieves cards from Kaiten. |
| [Update Card](actions/update-card.md) | update | Updates an existing card in Kaiten. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Current User](actions/retrieve-current-user.md) | read | Retrieves the current user from Kaiten. |
| [Retrieve List of Users](actions/retrieve-list-of-users.md) | read | Retrieves users from Kaiten. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve List of Spaces](actions/retrieve-list-of-spaces.md) | read | Retrieves spaces from Kaiten. |
| [Retrieve Space](actions/retrieve-space.md) | read | Retrieves a space from Kaiten. |

